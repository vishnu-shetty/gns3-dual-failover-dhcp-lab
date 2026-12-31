Dual-ISP Enterprise Network & DHCP Lab (GNS3)
1. Lab Overview
This GNS3 lab simulates an enterprise branch network (HDFC_BANK) connected to two Internet Service Providers (AIRTEL as Primary and TATA as Backup) to reach an external destination server (GOOGLE - 8.8.8.8). The main router (R1) also acts as a local DHCP Server to dynamically assign IP addresses to internal end-user hosts (PC1 and PC2).
Key Technologies Configured
IPv4 Subnetting & Interface Addressing
DHCP Server & Client Configuration (Cisco IOS & VPCS)
Static Routing & Floating Static Route (Primary/Backup ISP Failover)
---
2. Topology & IP Addressing Table
Device	Hostname	Interface	IP Address	Subnet Mask	Connected To
R1	`HDFC_BANK`	`FastEthernet0/0`	`192.168.1.100`	`255.255.255.0`	Switch (`e0`)
R1	`HDFC_BANK`	`FastEthernet0/1`	`192.168.15.1`	`255.255.255.0`	R5 (`FastEthernet0/1`)
R1	`HDFC_BANK`	`GigabitEthernet1/0`	`192.168.12.2`	`255.255.255.0`	R2 (`FastEthernet0/1`)
R2	`TATA`	`FastEthernet0/0`	`192.168.26.2`	`255.255.255.0`	R6 (`FastEthernet0/0`)
R2	`TATA`	`FastEthernet0/1`	`192.168.12.1`	`255.255.255.0`	R1 (`GigabitEthernet1/0`)
R5	`AIRTEL`	`FastEthernet0/0`	`192.168.56.2`	`255.255.255.0`	R6 (`FastEthernet0/1`)
R5	`AIRTEL`	`FastEthernet0/1`	`192.168.15.2`	`255.255.255.0`	R1 (`FastEthernet0/1`)
R6	`GOOGLE`	`FastEthernet0/0`	`192.168.26.1`	`255.255.255.0`	R2 (`FastEthernet0/0`)
R6	`GOOGLE`	`FastEthernet0/1`	`192.168.56.1`	`255.255.255.0`	R5 (`FastEthernet0/0`)
R6	`GOOGLE`	`Loopback0`	`8.8.8.8`	`255.255.255.255`	Simulated Internet DNS
PC1	`PC1`	`e0`	`192.168.1.1` (DHCP)	`255.255.255.0`	Switch (`e1`)
PC2	`PC2`	`e0`	`192.168.1.2` (DHCP)	`255.255.255.0`	Switch (`e2`)
---
3. Complete Device Configurations
R1 (`HDFC_BANK` - Main Router & DHCP Server)
```ios
enable
configure terminal
hostname HDFC_BANK

! --- LAN Interface ---
interface FastEthernet0/0
 description LAN_TO_SWITCH
 ip address 192.168.1.100 255.255.255.0
 no shutdown
exit

! --- WAN Interface to AIRTEL (Primary ISP) ---
interface FastEthernet0/1
 description WAN_TO_AIRTEL
 ip address 192.168.15.1 255.255.255.0
 no shutdown
exit

! --- WAN Interface to TATA (Backup ISP) ---
interface GigabitEthernet1/0
 description WAN_TO_TATA
 ip address 192.168.12.2 255.255.255.0
 no shutdown
exit

! --- DHCP Server Configuration ---
ip dhcp excluded-address 192.168.1.100
ip dhcp pool HDFC_LAN_POOL
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.100
 dns-server 8.8.8.8
exit

! --- Default Routes (Primary via AIRTEL, Backup via TATA) ---
ip route 0.0.0.0 0.0.0.0 192.168.15.2
ip route 0.0.0.0 0.0.0.0 192.168.12.1 10

end
write memory
```
---
R5 (`AIRTEL` - Primary ISP Router)
```ios
enable
configure terminal
hostname AIRTEL

! --- Link to GOOGLE ---
interface FastEthernet0/0
 description LINK_TO_GOOGLE
 ip address 192.168.56.2 255.255.255.0
 no shutdown
exit

! --- Link to HDFC_BANK ---
interface FastEthernet0/1
 description LINK_TO_HDFC_BANK
 ip address 192.168.15.2 255.255.255.0
 no shutdown
exit

! --- Static Routes ---
ip route 192.168.1.0 255.255.255.0 192.168.15.1
ip route 8.8.8.8 255.255.255.255 192.168.56.1

end
write memory
```
---
R2 (`TATA` - Backup ISP Router)
```ios
enable
configure terminal
hostname TATA

! --- Link to GOOGLE ---
interface FastEthernet0/0
 description LINK_TO_GOOGLE
 ip address 192.168.26.2 255.255.255.0
 no shutdown
exit

! --- Link to HDFC_BANK ---
interface FastEthernet0/1
 description LINK_TO_HDFC_BANK
 ip address 192.168.12.1 255.255.255.0
 no shutdown
exit

! --- Static Routes ---
ip route 192.168.1.0 255.255.255.0 192.168.12.2
ip route 8.8.8.8 255.255.255.255 192.168.26.1

end
write memory
```
---
R6 (`GOOGLE` - Destination Router)
```ios
enable
configure terminal
hostname GOOGLE

! --- Simulated Public Server IP ---
interface Loopback0
 description GOOGLE_DNS_SERVER
 ip address 8.8.8.8 255.255.255.255
exit

! --- Link to TATA ---
interface FastEthernet0/0
 description LINK_TO_TATA
 ip address 192.168.26.1 255.255.255.0
 no shutdown
exit

! --- Link to AIRTEL ---
interface FastEthernet0/1
 description LINK_TO_AIRTEL
 ip address 192.168.56.1 255.255.255.0
 no shutdown
exit

! --- Return Routes to HDFC_BANK LAN (Primary via AIRTEL, Backup via TATA) ---
ip route 192.168.1.0 255.255.255.0 192.168.56.2
ip route 192.168.1.0 255.255.255.0 192.168.26.2 10

end
write memory
```
---
End Devices (`PC1` & `PC2` - VPCS)
Run the following commands on both PC1 and PC2:
```text
ip dhcp
save
```
---
4. Verification & Testing Commands
Verify DHCP Leases (on `HDFC_BANK`):
```ios
   show ip dhcp binding
   ```
Verify Routing Tables (on all routers):
```ios
   show ip route
   ```
Test End-to-End Connectivity (from `PC1` and `PC2`):
```text
   ping 192.168.1.100
   ping 8.8.8.8
   trace 8.8.8.8
   ```
Test ISP Failover:
Shut down `FastEthernet0/1` on `HDFC_BANK` (the AIRTEL link).
Run `trace 8.8.8.8` from `PC1` to confirm traffic automatically switches to the backup path via TATA (`192.168.12.1` -> `192.168.26.1`).
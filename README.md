# Home-Network-Project
I am Learning Networking concepts through building my own home network. 
Home Network Project Documentation

### Goal:
Establish a basic home network in a dorm to practice network engineering, learn concepts, and implement best practices.

## Step 1: Initial Router Setup

### Items:

Item	Description
Desktop PC	With Ethernet port
Dorm Ethernet Wall Port	Provides WAN connectivity
Cisco ISR 4331/K9 Router	Enterprise-grade router
Ethernet Cables	For LAN/WAN connections

### Router Ports:

Port	Function
GigabitEthernet0/0/0	WAN input (dorm network)
GigabitEthernet0/0/1	LAN output (to PC)
GigabitEthernet0/0/2	Future expansion

### Physical Setup:

Connect dorm Ethernet port to GigabitEthernet0/0/0.

Connect PC to GigabitEthernet0/0/1.

Power on the router.

<details> <summary>CLI Configuration (via PuTTY)</summary>
### Access router via console
Router> enable
Router# configure terminal

### Set hostname
Router(config)# hostname Router1

### Configure WAN Interface
Router1(config)# interface GigabitEthernet0/0/0
Router1(config-if)# description Dorm-WAN
Router1(config-if)# ip address dhcp
Router1(config-if)# ip nat outside
Router1(config-if)# no shutdown
Router1(config-if)# exit

### Configure LAN Interface
Router1(config)# interface GigabitEthernet0/0/1
Router1(config-if)# description LAN-to-PC
Router1(config-if)# ip address 192.168.0.1 255.255.255.0
Router1(config-if)# ip nat inside
Router1(config-if)# no shutdown
Router1(config-if)# exit

### Configure DHCP Pool
Router1(config)# ip dhcp excluded-address 192.168.0.1
Router1(config)# ip dhcp pool LANPOOL
Router1(dhcp-config)# network 192.168.0.0 255.255.255.0
Router1(dhcp-config)# default-router 192.168.0.1
Router1(dhcp-config)# dns-server 8.8.8.8 1.1.1.1
Router1(dhcp-config)# exit

### Configure NAT Overload (PAT)
Router1(config)# access-list 1 permit 192.168.0.0 0.0.0.255
Router1(config)# ip nat inside source list 1 interface GigabitEthernet0/0/0 overload

### Save configuration
Router1(config)# exit
Router1# write memory

</details>

### Testing:

Verify PC receives a LAN IP in 192.168.0.x.

Test connectivity to router: ping 192.168.0.1.

WAN connectivity may fail due to dorm network NAT.

## Step 2: Initial Issues Observed

Unidentified Network on PC

PC did not receive DHCP IP from router.

DHCP Issues

Multiple overlapping pools caused no bindings.

Fixed by creating a single DHCP pool.

NAT / Internet Access Failures

Pinging external IPs (e.g., 8.8.8.8) failed.

Cause: WAN interface received private IP → double NAT.

Command Line Errors

Some commands failed due to incorrect mode/syntax.

Example: show running-config | section dhcp must run in privileged EXEC mode.

#Details
## Step 3: NAT / Double NAT Issue

Dorm network uses private IP addressing and NAT.

Direct ISR connection caused double NAT: dorm NAT + ISR NAT.

### Symptoms:

Cannot ping external IPs from LAN.

Intermittent DHCP failures.

Resolution Considered:

Use a gateway/passthrough device (e.g., Ubiquiti EdgeRouter Lite) between dorm wall port and ISR.

ISR receives routable IP from EdgeRouter, eliminating double NAT while preserving LAN setup.

## Step 4: Switch & Future Expansion

Short-term Expansion:

Add Gigabit switch to expand devices.

Connect switch to ISR LAN port (GigabitEthernet0/0/1).

## Future Additions:

Ubiquiti UniFi Security Gateway (USG) – network security testing.

Cisco Aironet 3802 Access Point – IoT and Wi-Fi expansion.

### Long-term (6+ months):

Add server for virtual/cloud environments.

Consider managed/unmanaged switch, VLANs, DHCP flow verification, trunk/access configurations.

## Step 5: Lessons Learned

Dorm networks often create NAT conflicts --> verify WAN IP type.

Cisco CLI requires strict context usage --> wrong mode causes command failures.

DHCP pools must be unique and match interface subnets.

Lab tools (Packet Tracer, GNS3) are useful, but real hardware exposes real-world NAT and ISP issues.

Passthrough/gateway devices allow proper routing/NAT without redesigning LAN.

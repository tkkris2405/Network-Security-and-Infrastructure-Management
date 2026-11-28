# Network-Security-and-Infrastructure-Management
Enterprise Network Design and Security Project Using Cisco Packet Tracer
Project Overview

This project demonstrates the design and implementation of a small enterprise network using Cisco Packet Tracer. The network was built to simulate a real-world organizational environment and incorporates routing, switching, network security, and IP address management technologies.

The project consists of two routers, two switches, multiple VLANs, end-user devices, and a server. Several CCNA-level networking concepts such as VLANs, VLSM, DHCP, OSPF, EtherChannel, STP, ACLs, NAT, SSH, and Port Security have been implemented.

Network Topology

The network consists of:

Router 1 (Internal/Enterprise Router)
Router 2 (External/ISP Router)
Switch 0
Switch 1
PC0
PC1
Server

Router 1 is connected to the switches and performs inter-VLAN routing. Router 2 represents an external network and is connected to the server. Both routers communicate using OSPF.

Features Implemented
1. VLAN Configuration

Three VLANs were created to logically separate the network:

VLAN 10 - Sales Department
VLAN 20 - HR Department
VLAN 99 - Management VLAN

This reduces broadcast traffic and improves network security.

2. VLSM (Variable Length Subnet Masking)

VLSM was implemented to efficiently utilize IP addresses by assigning different subnet sizes according to network requirements.

Example:

VLAN 10 → 192.168.10.0/26
VLAN 20 → 192.168.10.64/27
VLAN 99 → 192.168.10.96/28
Router-to-Router Link → 10.10.10.0/30
Server Network → 172.16.1.0/24
3. Router-on-a-Stick

Router 1 was configured with subinterfaces and IEEE 802.1Q encapsulation to enable communication between different VLANs.

Benefits:

Inter-VLAN Routing
Reduced hardware requirements
Efficient network management
4. DHCP (Dynamic Host Configuration Protocol)

DHCP pools were configured on Router 1.

Functions:

Automatically assigns IP addresses
Assigns subnet mask
Assigns default gateway
Reduces manual configuration

Result: PC devices automatically receive IP addresses from the DHCP server.

5. OSPF (Open Shortest Path First)

OSPF was configured between Router 1 and Router 2.

Purpose:

Dynamic route exchange
Automatic route updates
Scalability for large networks

Verification:

Shell
show ip ospf neighbor

The routers successfully formed an OSPF neighbor relationship.

6. EtherChannel (LACP)

Two physical links between Switch 0 and Switch 1 were bundled into a single logical connection using LACP.

Benefits:

Increased bandwidth
Link redundancy
Load balancing

Verification:

Shell
show etherchannel summary
7. Spanning Tree Protocol (Rapid PVST+)

Rapid PVST+ was configured to prevent switching loops and maintain network stability.

Benefits:

Loop prevention
Faster convergence
Improved network reliability

Verification:

Shell
show spanning-tree
8. SSH (Secure Shell)

SSH was configured on network devices to enable secure remote administration.

Benefits:

Encrypted communication
Secure user authentication
Remote device management

Example:

Shell
ssh -l admin 192.168.10.98
9. Port Security

Port Security was implemented on access ports connected to end devices.

Features:

Sticky MAC addresses
Maximum MAC limit
Unauthorized device protection

Benefits:

Prevents unauthorized access
Enhances network security
10. Access Control Lists (ACL)

ACLs were configured to control traffic flow between networks.

Functions:

Traffic filtering
Access control
Security policy enforcement

Verification:

Shell
show access-lists
11. Network Address Translation (NAT/PAT)

NAT was configured on Router 1.

Functions:

Translates private IP addresses
Allows communication with external networks
Conserves IP addresses using PAT

Verification:

Shell
show ip nat translations
Testing and Verification

The following tests were performed successfully:

DHCP Verification
Shell
show ip dhcp binding

PCs successfully received IP addresses dynamically.

VLAN Verification
Shell
show vlan brief

All VLANs were created successfully.

EtherChannel Verification
Shell
show etherchannel summary

Port-channel status showed SU (Layer 2 EtherChannel operational).

OSPF Verification
Shell
show ip ospf neighbor

Neighbor state reached FULL.

SSH Verification

Successfully logged into switches and routers remotely using SSH.

Connectivity Testing
Shell
ping

Successful communication between:

PC0 and Router 1
PC1 and Router 1
PC0 and PC1
PCs and Server
Router 1 and Router 2
Skills Demonstrated
VLAN Configuration
VLSM Subnetting
Router-on-a-Stick
DHCP
OSPF
EtherChannel (LACP)
Rapid PVST+
NAT/PAT
ACL
SSH
Port Security
Enterprise Network Design
Cisco IOS CLI Configuration
Conclusion

This project demonstrates a complete enterprise network implementation using Cisco Packet Tracer. By integrating VLANs, VLSM, DHCP, OSPF, NAT, EtherChannel, STP, SSH, ACLs, and Port Security, the network achieves secure communication, efficient routing, scalability, and centralized management. This project provided hands-on experience in core networking and network security concepts commonly used in real-world enterprise environments.

Author: Krishna
 Domain: Networking & Cybersecurity
 Tools Used: Cisco Packet Tracer, Cisco IOS CLI

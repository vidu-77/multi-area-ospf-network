# Multi-Area OSPF Network: 16 Routers, 3 Areas (Cisco Packet Tracer)

A 16-router multi-area OSPF network built in Cisco Packet Tracer. The routers are split into three OSPF areas (Area 10, Area 0 and Area 20) joined by two Area Border Routers (ABRs). The ABRs run route summarization to keep routing tables small, and all LAN ports are passive.

![Network topology](images/topology.png)


## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Topology and Area Design](#topology-and-area-design)
- [IP Addressing](#ip-addressing)
- [Router Configuration](#router-configuration)
- [Passive Interfaces](#passive-interfaces)
- [Route Summarization](#route-summarization)
- [Verification](#verification)
- [Repository Contents](#repository-contents)
- [Skills Demonstrated](#skills-demonstrated)

## Overview

OSPF is a link-state routing protocol. In a large network, a single OSPF area makes every router keep the full link-state database, and one topology change affects every router. Multi-area OSPF fixes this by splitting the network into areas that all connect to the backbone, Area 0.

This project has:

- **16 Cisco 1941 routers** (Router0 to Router15) in a chain, joined by serial links (DTE cables)
- **16 LANs**, each with one 2960 switch and two PCs (32 PCs in total)
- **3 OSPF areas:** Area 10, Area 0 (backbone) and Area 20
- **2 ABRs:** Router4 and Router11
- **OSPF process ID 150** on every router, with a manually set router ID

## Key Features

| Feature | Details |
|---|---|
| Multi-area OSPF | 3 areas: Area 10, Area 0 (backbone), Area 20 |
| Area Border Routers | Router4 (Area 10 and 0) and Router11 (Area 0 and 20) |
| Manual router IDs | Unique ID per router (`1.1.1.1` to `16.16.16.16`) |
| Passive interfaces | `passive-interface g0/0` on all 16 routers, so no OSPF hellos go out of the LAN ports |
| Route summarization | Configured on both ABRs with `area range` |
| /30 point-to-point links | 15 serial links, one /30 network each |
| Inter-area routing | Routes between areas appear as `O IA` in the routing tables |

## Topology and Area Design

| Area | Type | Routers | LAN networks |
|---|---|---|---|
| Area 10 | Non-backbone | Router0, Router1, Router2, Router3, Router4 | 192.168.1.0 to 192.168.5.0 /24 |
| Area 0 | Backbone | Router5 to Router10 (plus the Router4 and Router11 link sides) | 192.168.6.0 to 192.168.11.0 /24 |
| Area 20 | Non-backbone | Router11, Router12, Router13, Router14, Router15 | 192.168.12.0 to 192.168.16.0 /24 |

| ABR | Connects | Interfaces in each area |
|---|---|---|
| Router4 | Area 10 and Area 0 | Area 10: Gi0/0 and Se0/1/0. Area 0: Se0/1/1 (50.0/30 link) |
| Router11 | Area 0 and Area 20 | Area 0: Se0/1/0 (110.0/30 link). Area 20: Gi0/0 and Se0/1/1 |

## IP Addressing

**Rules**

- LANs use `192.168.X.0/24`. The router takes `192.168.X.1` on Gi0/0.
- Serial links use /30 networks (`255.255.255.252`). Link `10.0/30` uses the network `10.10.10.0`, link `20.0/30` uses `20.20.20.0`, and so on up to `150.150.150.0`.
- On each serial link, the left router takes `.1` and the right router takes `.2`.
- `Se0/1/0` faces the previous (left) router and `Se0/1/1` faces the next (right) router. Router0 has only `Se0/1/0`.
- Router ID: the LAN number repeated four times (for example, LAN `192.168.1.0` gives `1.1.1.1`).
- PCs use `192.168.X.2` and `192.168.X.3`, with `192.168.X.1` as the default gateway.

### LAN addressing and router IDs

| Router | Area | Router ID | Gi0/0 IP | LAN network | PCs |
|---|---|---|---|---|---|
| Router0 | 10 | 1.1.1.1 | 192.168.1.1 | 192.168.1.0/24 | PC0, PC1 |
| Router1 | 10 | 2.2.2.2 | 192.168.2.1 | 192.168.2.0/24 | PC2, PC3 |
| Router2 | 10 | 3.3.3.3 | 192.168.3.1 | 192.168.3.0/24 | PC4, PC5 |
| Router3 | 10 | 4.4.4.4 | 192.168.4.1 | 192.168.4.0/24 | PC6, PC7 |
| Router4 (ABR) | 10 | 5.5.5.5 | 192.168.5.1 | 192.168.5.0/24 | PC8, PC9 |
| Router5 | 0 | 6.6.6.6 | 192.168.6.1 | 192.168.6.0/24 | PC10, PC11 |
| Router6 | 0 | 7.7.7.7 | 192.168.7.1 | 192.168.7.0/24 | PC12, PC13 |
| Router7 | 0 | 8.8.8.8 | 192.168.8.1 | 192.168.8.0/24 | PC14, PC15 |
| Router8 | 0 | 9.9.9.9 | 192.168.9.1 | 192.168.9.0/24 | PC16, PC17 |
| Router9 | 0 | 10.10.10.10 | 192.168.10.1 | 192.168.10.0/24 | PC18, PC19 |
| Router10 | 0 | 11.11.11.11 | 192.168.11.1 | 192.168.11.0/24 | PC20, PC21 |
| Router11 (ABR) | 20 | 12.12.12.12 | 192.168.12.1 | 192.168.12.0/24 | PC22, PC23 |
| Router12 | 20 | 13.13.13.13 | 192.168.13.1 | 192.168.13.0/24 | PC24, PC25 |
| Router13 | 20 | 14.14.14.14 | 192.168.14.1 | 192.168.14.0/24 | PC26, PC27 |
| Router14 | 20 | 15.15.15.15 | 192.168.15.1 | 192.168.15.0/24 | PC28, PC29 |
| Router15 | 20 | 16.16.16.16 | 192.168.16.1 | 192.168.16.0/24 | PC30, PC31 |

### Serial link addressing

| Link | Network | Left router (.1) | Right router (.2) | Area |
|---|---|---|---|---|
| 10.0/30 | 10.10.10.0/30 | Router0 Se0/1/0 (10.10.10.1) | Router1 Se0/1/0 (10.10.10.2) | 10 |
| 20.0/30 | 20.20.20.0/30 | Router1 Se0/1/1 (20.20.20.1) | Router2 Se0/1/0 (20.20.20.2) | 10 |
| 30.0/30 | 30.30.30.0/30 | Router2 Se0/1/1 (30.30.30.1) | Router3 Se0/1/0 (30.30.30.2) | 10 |
| 40.0/30 | 40.40.40.0/30 | Router3 Se0/1/1 (40.40.40.1) | Router4 Se0/1/0 (40.40.40.2) | 10 |
| 50.0/30 | 50.50.50.0/30 | Router4 Se0/1/1 (50.50.50.1) | Router5 Se0/1/0 (50.50.50.2) | 0 |
| 60.0/30 | 60.60.60.0/30 | Router5 Se0/1/1 (60.60.60.1) | Router6 Se0/1/0 (60.60.60.2) | 0 |
| 70.0/30 | 70.70.70.0/30 | Router6 Se0/1/1 (70.70.70.1) | Router7 Se0/1/0 (70.70.70.2) | 0 |
| 80.0/30 | 80.80.80.0/30 | Router7 Se0/1/1 (80.80.80.1) | Router8 Se0/1/0 (80.80.80.2) | 0 |
| 90.0/30 | 90.90.90.0/30 | Router8 Se0/1/1 (90.90.90.1) | Router9 Se0/1/0 (90.90.90.2) | 0 |
| 100.0/30 | 100.100.100.0/30 | Router9 Se0/1/1 (100.100.100.1) | Router10 Se0/1/0 (100.100.100.2) | 0 |
| 110.0/30 | 110.110.110.0/30 | Router10 Se0/1/1 (110.110.110.1) | Router11 Se0/1/0 (110.110.110.2) | 0 |
| 120.0/30 | 120.120.120.0/30 | Router11 Se0/1/1 (120.120.120.1) | Router12 Se0/1/0 (120.120.120.2) | 20 |
| 130.0/30 | 130.130.130.0/30 | Router12 Se0/1/1 (130.130.130.1) | Router13 Se0/1/0 (130.130.130.2) | 20 |
| 140.0/30 | 140.140.140.0/30 | Router13 Se0/1/1 (140.140.140.1) | Router14 Se0/1/0 (140.140.140.2) | 20 |
| 150.0/30 | 150.150.150.0/30 | Router14 Se0/1/1 (150.150.150.1) | Router15 Se0/1/0 (150.150.150.2) | 20 |

## Router Configuration

Each router has interface configuration first and OSPF configuration after it. Enter the commands in global configuration mode. Click a router to expand its configuration.

### Area 10

<details>
<summary><b>Router0</b></summary>

```text
! Interfaces
interface g0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
interface se0/1/0
ip address 10.10.10.1 255.255.255.252
no shutdown

! OSPF
router ospf 150
router-id 1.1.1.1
network 192.168.1.0 0.0.0.255 area 10
network 10.10.10.0 0.0.0.3 area 10
passive-interface g0/0
exit
```
</details>

<details>
<summary><b>Router1</b></summary>

```text
! Interfaces
interface g0/0
ip address 192.168.2.1 255.255.255.0
no shutdown
interface se0/1/0
ip address 10.10.10.2 255.255.255.252
no shutdown
interface se0/1/1
ip address 20.20.20.1 255.255.255.252
no shutdown

! OSPF
router ospf 150
router-id 2.2.2.2
network 192.168.2.0 0.0.0.255 area 10
network 10.10.10.0 0.0.0.3 area 10
network 20.20.20.0 0.0.0.3 area 10
passive-interface g0/0
exit
```
</details>

<details>
<summary><b>Router2</b></summary>

```text
! Interfaces
interface g0/0
ip address 192.168.3.1 255.255.255.0
no shutdown
interface se0/1/0
ip address 20.20.20.2 255.255.255.252
no shutdown
interface se0/1/1
ip address 30.30.30.1 255.255.255.252
no shutdown

! OSPF
router ospf 150
router-id 3.3.3.3
network 192.168.3.0 0.0.0.255 area 10
network 20.20.20.0 0.0.0.3 area 10
network 30.30.30.0 0.0.0.3 area 10
passive-interface g0/0
exit
```
</details>

<details>
<summary><b>Router3</b></summary>

```text
! Interfaces
interface g0/0
ip address 192.168.4.1 255.255.255.0
no shutdown
interface se0/1/0
ip address 30.30.30.2 255.255.255.252
no shutdown
interface se0/1/1
ip address 40.40.40.1 255.255.255.252
no shutdown

! OSPF
router ospf 150
router-id 4.4.4.4
network 192.168.4.0 0.0.0.255 area 10
network 30.30.30.0 0.0.0.3 area 10
network 40.40.40.0 0.0.0.3 area 10
passive-interface g0/0
exit
```
</details>

<details>
<summary><b>Router4 (ABR)</b></summary>

```text
! Interfaces
interface g0/0
ip address 192.168.5.1 255.255.255.0
no shutdown
interface se0/1/0
ip address 40.40.40.2 255.255.255.252
no shutdown
interface se0/1/1
ip address 50.50.50.1 255.255.255.252
no shutdown

! OSPF
router ospf 150
router-id 5.5.5.5
network 192.168.5.0 0.0.0.255 area 10
network 40.40.40.0 0.0.0.3 area 10
network 50.50.50.0 0.0.0.3 area 0
passive-interface g0/0
area 10 range 192.168.0.0 255.255.252.0
area 10 range 192.168.4.0 255.255.254.0
exit
```
</details>

### Area 0 (backbone)

<details>
<summary><b>Router5</b></summary>

```text
! Interfaces
interface g0/0
ip address 192.168.6.1 255.255.255.0
no shutdown
interface se0/1/0
ip address 50.50.50.2 255.255.255.252
no shutdown
interface se0/1/1
ip address 60.60.60.1 255.255.255.252
no shutdown

! OSPF
router ospf 150
router-id 6.6.6.6
network 192.168.6.0 0.0.0.255 area 0
network 50.50.50.0 0.0.0.3 area 0
network 60.60.60.0 0.0.0.3 area 0
passive-interface g0/0
exit
```
</details>

<details>
<summary><b>Router6</b></summary>

```text
! Interfaces
interface g0/0
ip address 192.168.7.1 255.255.255.0
no shutdown
interface se0/1/0
ip address 60.60.60.2 255.255.255.252
no shutdown
interface se0/1/1
ip address 70.70.70.1 255.255.255.252
no shutdown

! OSPF
router ospf 150
router-id 7.7.7.7
network 192.168.7.0 0.0.0.255 area 0
network 60.60.60.0 0.0.0.3 area 0
network 70.70.70.0 0.0.0.3 area 0
passive-interface g0/0
exit
```
</details>

<details>
<summary><b>Router7</b></summary>

```text
! Interfaces
interface g0/0
ip address 192.168.8.1 255.255.255.0
no shutdown
interface se0/1/0
ip address 70.70.70.2 255.255.255.252
no shutdown
interface se0/1/1
ip address 80.80.80.1 255.255.255.252
no shutdown

! OSPF
router ospf 150
router-id 8.8.8.8
network 192.168.8.0 0.0.0.255 area 0
network 70.70.70.0 0.0.0.3 area 0
network 80.80.80.0 0.0.0.3 area 0
passive-interface g0/0
exit
```
</details>

<details>
<summary><b>Router8</b></summary>

```text
! Interfaces
interface g0/0
ip address 192.168.9.1 255.255.255.0
no shutdown
interface se0/1/0
ip address 80.80.80.2 255.255.255.252
no shutdown
interface se0/1/1
ip address 90.90.90.1 255.255.255.252
no shutdown

! OSPF
router ospf 150
router-id 9.9.9.9
network 192.168.9.0 0.0.0.255 area 0
network 80.80.80.0 0.0.0.3 area 0
network 90.90.90.0 0.0.0.3 area 0
passive-interface g0/0
exit
```
</details>

<details>
<summary><b>Router9</b></summary>

```text
! Interfaces
interface g0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
interface se0/1/0
ip address 90.90.90.2 255.255.255.252
no shutdown
interface se0/1/1
ip address 100.100.100.1 255.255.255.252
no shutdown

! OSPF
router ospf 150
router-id 10.10.10.10
network 192.168.10.0 0.0.0.255 area 0
network 90.90.90.0 0.0.0.3 area 0
network 100.100.100.0 0.0.0.3 area 0
passive-interface g0/0
exit
```
</details>

<details>
<summary><b>Router10</b></summary>

```text
! Interfaces
interface g0/0
ip address 192.168.11.1 255.255.255.0
no shutdown
interface se0/1/0
ip address 100.100.100.2 255.255.255.252
no shutdown
interface se0/1/1
ip address 110.110.110.1 255.255.255.252
no shutdown

! OSPF
router ospf 150
router-id 11.11.11.11
network 192.168.11.0 0.0.0.255 area 0
network 100.100.100.0 0.0.0.3 area 0
network 110.110.110.0 0.0.0.3 area 0
passive-interface g0/0
exit
```
</details>

### Area 20

<details>
<summary><b>Router11 (ABR)</b></summary>

```text
! Interfaces
interface g0/0
ip address 192.168.12.1 255.255.255.0
no shutdown
interface se0/1/0
ip address 110.110.110.2 255.255.255.252
no shutdown
interface se0/1/1
ip address 120.120.120.1 255.255.255.252
no shutdown

! OSPF
router ospf 150
router-id 12.12.12.12
network 192.168.12.0 0.0.0.255 area 20
network 110.110.110.0 0.0.0.3 area 0
network 120.120.120.0 0.0.0.3 area 20
passive-interface g0/0
area 20 range 192.168.12.0 255.255.252.0
exit
```
</details>

<details>
<summary><b>Router12</b></summary>

```text
! Interfaces
interface g0/0
ip address 192.168.13.1 255.255.255.0
no shutdown
interface se0/1/0
ip address 120.120.120.2 255.255.255.252
no shutdown
interface se0/1/1
ip address 130.130.130.1 255.255.255.252
no shutdown

! OSPF
router ospf 150
router-id 13.13.13.13
network 192.168.13.0 0.0.0.255 area 20
network 120.120.120.0 0.0.0.3 area 20
network 130.130.130.0 0.0.0.3 area 20
passive-interface g0/0
exit
```
</details>

<details>
<summary><b>Router13</b></summary>

```text
! Interfaces
interface g0/0
ip address 192.168.14.1 255.255.255.0
no shutdown
interface se0/1/0
ip address 130.130.130.2 255.255.255.252
no shutdown
interface se0/1/1
ip address 140.140.140.1 255.255.255.252
no shutdown

! OSPF
router ospf 150
router-id 14.14.14.14
network 192.168.14.0 0.0.0.255 area 20
network 130.130.130.0 0.0.0.3 area 20
network 140.140.140.0 0.0.0.3 area 20
passive-interface g0/0
exit
```
</details>

<details>
<summary><b>Router14</b></summary>

```text
! Interfaces
interface g0/0
ip address 192.168.15.1 255.255.255.0
no shutdown
interface se0/1/0
ip address 140.140.140.2 255.255.255.252
no shutdown
interface se0/1/1
ip address 150.150.150.1 255.255.255.252
no shutdown

! OSPF
router ospf 150
router-id 15.15.15.15
network 192.168.15.0 0.0.0.255 area 20
network 140.140.140.0 0.0.0.3 area 20
network 150.150.150.0 0.0.0.3 area 20
passive-interface g0/0
exit
```
</details>

<details>
<summary><b>Router15</b></summary>

```text
! Interfaces
interface g0/0
ip address 192.168.16.1 255.255.255.0
no shutdown
interface se0/1/0
ip address 150.150.150.2 255.255.255.252
no shutdown

! OSPF
router ospf 150
router-id 16.16.16.16
network 192.168.16.0 0.0.0.255 area 20
network 150.150.150.0 0.0.0.3 area 20
passive-interface g0/0
exit
```
</details>

## Passive Interfaces

The LAN port (Gi0/0) on every router only faces PCs, so it does not need to send OSPF hello packets. Making it passive stops the hellos, which is more secure and saves bandwidth. The LAN is still advertised into OSPF because of its `network` statement.

```text
router ospf 150
passive-interface g0/0
exit
```

This command is already included in every router configuration above. Check it with `show ip protocols`: Gi0/0 is listed under Passive Interface(s).

## Route Summarization

Summarization is configured on the ABRs with `area range`. It replaces several routes with one summary route, so the routing tables in the other areas get smaller.

| ABR | Area | LANs covered | Summary route |
|---|---|---|---|
| Router4 | 10 | 192.168.1.0, 192.168.2.0, 192.168.3.0 | 192.168.0.0/22 |
| Router4 | 10 | 192.168.4.0, 192.168.5.0 | 192.168.4.0/23 |
| Router11 | 20 | 192.168.12.0, 192.168.13.0, 192.168.14.0, 192.168.15.0 | 192.168.12.0/22 |

The ranges are split on purpose. One large range such as `192.168.0.0/21` would also cover LANs 6 and 7, which belong to Area 0. The serial link networks are not contiguous, so they are not summarized. LAN `192.168.16.0` stands alone and stays as a /24.

```text
! Router4
router ospf 150
area 10 range 192.168.0.0 255.255.252.0
area 10 range 192.168.4.0 255.255.254.0
exit

! Router11
router ospf 150
area 20 range 192.168.12.0 255.255.252.0
exit
```

**Before and after:** on Router5, `show ip route ospf` lists five separate `O IA` routes for the Area 10 LANs before summarization. After summarization it lists two (`192.168.0.0/22` and `192.168.4.0/23`).

## Verification

| Test | Command | Expected result |
|---|---|---|
| Interface status | `show ip interface brief` | Used interfaces are up/up with the correct IPs |
| OSPF neighbours | `show ip ospf neighbor` | Directly connected routers are in the FULL state |
| OSPF details | `show ip protocols` | Process 150 with the correct router ID and networks, and Gi0/0 listed as passive |
| Intra-area routes | `show ip route ospf` | Routes from the same area are marked `O` |
| Inter-area routes | `show ip route ospf` on Router0, Router5 or Router15 | Routes from other areas are marked `O IA` |
| ABR check | `show ip ospf` on Router4 and Router11 | Reports an area border router |
| End-to-end ping | `ping 192.168.16.2` from PC0 | Replies from the Area 20 PC |
| Path trace | `tracert 192.168.16.2` from PC0 | Path crosses Area 10, Area 0, then Area 20 |

## Repository Contents

```text
.
├── README.md
├── 16Router_OSPF_Network.pkt   # Packet Tracer file
└── images/
    ├── topology.png
    ├── router5-before-summarization.png
    ├── router5-after-summarization.png
    └── ping-test.png and router configuration screenshots
```


## Skills Demonstrated

- Multi-area OSPF design and configuration
- ABR configuration and inter-area routing
- Router ID planning and /30 point-to-point addressing
- OSPF route summarization with `area range`
- Passive interface configuration to secure LAN-facing ports
- Verification with `show` commands, ping and tracert
- Network documentation

## Tools

- Cisco Packet Tracer
- Cisco 1941 routers, 2960 switches
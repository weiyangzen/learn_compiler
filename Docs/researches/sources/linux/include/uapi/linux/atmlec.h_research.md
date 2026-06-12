# Research: sources/linux/include/uapi/linux/atmlec.h

## Purpose
`atmlec.h` defines the LAN Emulation Client userspace/kernel control ABI for ATM LANE.

## Important APIs/Data Structures
Ioctls include `ATMLEC_CTRL`, `ATMLEC_DATA`, and `ATMLEC_MCAST`. The message type enum covers address resolution, config, topology change, flush, ARP update, VLAN, bridge decision, and related LEC events. `struct atmlec_config_msg` carries LEC IDs and addresses. `struct atmlec_msg` is the main message union, and `struct atmlec_ioc` carries device number, ATM address, and receive file descriptor.

## Control Flow
The LEC daemon opens control/data/multicast sockets, exchanges `atmlec_msg` records with the kernel, updates address mappings, handles flush/topology events, and supplies configuration and receive descriptors.

## Dependencies
The header includes `linux/atmapi.h`, `linux/atmioc.h`, `linux/atm.h`, `linux/if_ether.h`, and `linux/types.h`.

## Integration Points
It integrates user-mode LANE daemons with the kernel ATM LEC implementation and Ethernet bridging behavior.

## Risks
Control messages affect address resolution and bridging decisions; stale mappings can blackhole or misroute traffic. `MAX_LEC_ITF` bounds interface indexing.

## Test/Build Signals
Signals include daemon compile tests, control/data/multicast socket setup tests, message parsing tests for each type, and LANE connectivity with topology change and flush scenarios.

# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_b0_internal.h

## Purpose
`hw_atl_b0_internal.h` defines B0-specific constants for hardware limits, descriptor layouts, filters, interrupts, MPI registers, buffer allocation, RSS, traffic classes, LRO, firmware expectations, PTP, descriptor bounds, and RSS control bit patterns.

## Important APIs/Data Structures
- MTU/ring constants: standard/jumbo MTU, TX/RX ring counts, max rings, TXD/RXD sizes.
- Filter limits: unicast and multicast filter maximums, MAC filter index range, L2 filter actions.
- Descriptor masks cover TX data/context descriptors, VLAN/FCS/IP/TCP/UDP checksums, LSO, writeback, VXLAN, IPv6/TCP context flags, TX context length/VLAN/L2/L3/L4/MSS fields, RX done/EOP/error/RSS/packet type/header/LRO fields, and VLAN packet type flags.
- PTP buffer constants reserve TX/RX buffer space, while RSS constants define redirection table size, bits, max queues, and TC modes.
- LRO, firmware semaphore, firmware version, interrupt moderation, min/max descriptor, and RSS enable patterns are centralized here.

## Control Flow
The header contains constants only. `hw_atl_b0.c` uses them to populate caps, program QoS/offloads/RSS, format descriptors, parse writebacks, configure PTP rings, set interrupt moderation, and validate descriptor limits.

## Dependencies
It includes `../aq_common.h` for common configuration and type constants.

## Integration Points
B0 capability definitions expose these limits to `aq_nic_cfg_s`. Ring allocation uses descriptor sizes and min/max counts via hardware caps. NIC QoS and PTP code depend indirectly on TC, RSS, and PTP buffer constants.

## Risks
- Descriptor and writeback masks must match silicon layout exactly; mistakes cause data corruption or bad RX metadata.
- PTP and normal traffic share hardware buffers; constants must match QoS setup to avoid starving a TC.
- RSS enable patterns encode TC mode assumptions also used by `aq_nic_cfg_update_num_vecs()`.
- Interrupt moderation min/max names are easy to misuse; implementation should clamp max with max and min with min semantics.

## Test/Build Signals
Build coverage validates macro syntax and referenced constants. Runtime signals include correct descriptor count limits, RSS table behavior in 4-TC and 8-TC modes, PTP buffer reservation, LRO descriptor parsing, VLAN/filter actions, and interrupt moderation register values.

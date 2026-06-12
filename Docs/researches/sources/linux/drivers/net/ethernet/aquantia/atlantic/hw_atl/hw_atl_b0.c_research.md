# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_b0.c

## Purpose
`hw_atl_b0.c` implements the `aq_hw_ops` backend for Atlantic B0/B1 hardware. It extends the A0-style datapath with multi-traffic-class QoS, richer offloads, VLAN/L2/L3/L4 filters, PTP timestamp hardware, GPIO controls, loopback, MAC temperature sensing, SMBus module EEPROM reads, and enhanced interrupt moderation.

## Important APIs/Data Structures
- `hw_atl_b0_caps_aqc100/107/108/109/111/112` describe media type, speeds, offload features, TC/RSS/vector limits, MTU, and quirks.
- Lifecycle hooks include reset, init, start, stop, MAC address set, flow control set, offload set, and loopback set.
- Ring hooks include normal TX/RX and PTP hardware timestamp RX fill/receive operations.
- Filtering hooks include packet filter, multicast list, L2 ethertype, L3/L4, VLAN table, and VLAN control.
- PTP hooks include get/adjust/set/convert clock, frequency adjust, GPIO pulse, EXTS GPIO enable, sync timestamp read, RX appended timestamp extraction, and hardware timestamp writeback extraction.
- Utility hooks include MAC temperature and module EEPROM reads through SMBus0.

## Control Flow
Initialization resets through `hw_atl_utils_soft_reset`, sets firmware `MPI_RESET`, initializes TX/RX paths according to TC mode, programs MAC, link speed, firmware `MPI_INIT`, QoS, RSS table/hash, DMA request limits, initial stats, interrupt global/mapping registers, optional link IRQ map, and offloads. QoS divides TX/RX buffer space across configured TCs, reserves PTP buffer space when PTP is active, maps priorities, and later applies per-TC min/max rate limits.

TX descriptor emission handles TCP and UDP GSO context descriptors, VLAN context descriptors, data descriptors, checksum/LSO/VLAN flags, EOP/writeback, and ring tail update. RX receive parses B0 writebacks into software buffer state, including checksum, RSS, VLAN, LRO/jumbo chaining, and errors. PTP support reads/adjusts clocks using firmware requests and MAC/PHY counter math, extracts appended RX timestamps, drains a hardware timestamp completion ring, controls GPIO pulse/EXTS, and reads sync timestamps through PHY registers.

## Dependencies
It depends on `aq_hw.h`, `aq_hw_utils.h`, `aq_ring.h`, `aq_nic.h`, `aq_phy.h`, B0 internal constants, low-level register accessors, firmware mailbox/request structures, and Linux constants for networking, VLAN, PTP, MDIO, and time units.

## Integration Points
`aq_pci_func.c` selects `hw_atl_ops_b0` for B0/B1 device IDs and aliases B1 ops to B0 via the header. `aq_nic.c` calls generic lifecycle/filter/offload/IRQ/TC ops. `aq_vec.c` and `aq_ring.c` call ring ops during datapath processing. `aq_ptp.c` relies heavily on the PTP and hardware timestamp ops in this file. `aq_phy.c` is used for B0 EXTS/sync timestamp control.

## Risks
- Multi-TC, PTP-reserved TC, and RSS ring mapping must remain consistent with `aq_nic_cfg_s`.
- PTP frequency adjustment math uses fixed MAC/PHY counter assumptions and firmware request layouts; overflow or rounding mistakes affect clock accuracy.
- SMBus EEPROM reads rely on polling and ACK semantics; module access can fail or block on a busy bus.
- VLAN/L2/L3/L4 filters consume hardware filter locations and must coordinate with `aq_nic` reservation state.
- The listed source contains an apparent duplicated `#define get_ptp_ts_val_u64(self, indx) \` line, a build-risk signal in this snapshot.

## Test/Build Signals
Build coverage should include PTP, VLAN filtering, TC offload, LRO/GSO, and module EEPROM paths. Runtime signals include successful B0/B1 probe, RX/TX under VLAN/GSO/LRO, RSS distribution, link IRQ operation, interrupt moderation updates under speed changes, PTP clock registration and timestamp delivery, TC rate limiting, loopback modes, MAC temperature reads, SMBus EEPROM reads, and clean descriptor cache invalidation on stop.

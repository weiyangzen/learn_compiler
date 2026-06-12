# Research: sources/linux/drivers/net/ethernet/intel/igbvf/igbvf.h

## Purpose
This is the main private header for the `igbvf` driver. It defines driver constants, state enums, ring and adapter data structures, board descriptors, hardware capability flags, descriptor access macros, and cross-file function prototypes.

## Important APIs/Data Structures
Important constants include interrupt throttle presets, interrupt mode identifiers, Tx/Rx descriptor min/default/max counts, Rx descriptor threshold values, frame-size limits, flow-control defaults, queue wake thresholds, and maximum MAC filter count. `enum latency_range` models adaptive interrupt moderation states. `enum igbvf_boards` maps PCI table entries to board info.

`struct igbvf_buffer` stores per-descriptor DMA/skb/page state for both Tx and Rx. `union igbvf_desc` overlays advanced Rx, advanced Tx, and Tx context descriptors. `struct igbvf_ring` stores descriptor memory, DMA address, producer/consumer indices, NAPI state, interrupt moderation fields, and queue stats. `struct igbvf_adapter` is the driver-private netdev state with PCI/netdev references, one Tx and one Rx ring, mailbox-backed hardware state, stats, interrupts, timers, work items, VLAN state, feature flags, and reset/link state. `struct igbvf_info` describes board-specific initialization.

## Control Flow
This header has no executable flow, but it defines the shared state machine used by the driver. The state bits `__IGBVF_TESTING`, `__IGBVF_RESETTING`, and `__IGBVF_DOWN` gate open, reset, Tx, NAPI, and watchdog paths. Ring indices defined here drive allocation, cleanup, Tx queueing, and Rx replenishment in `netdev.c`.

## Dependencies
It includes Linux timer, I/O, netdevice, and VLAN headers and the local hardware header `vf.h`. It is included by `netdev.c` and `ethtool.c`, making it the contract between user-facing operations, device lifecycle code, and low-level VF hardware operations.

## Integration Points
`netdev.c` owns allocation and mutation of `struct igbvf_adapter` and `struct igbvf_ring`. `ethtool.c` reads adapter stats and ring counts through these structures. `vf.c` and `mbx.c` operate through `adapter->hw`, whose type is included from `vf.h`. The external prototypes here allow ethtool and netdev code to share reset, resource, and stats routines.

## Risks
Structure layout is used by ethtool stat offset tables, so changing fields can affect userspace stats reporting. Ring fields are touched by interrupt, NAPI, watchdog, open/close, and ethtool resize paths, making producer/consumer and resource lifetime bugs likely if ownership is unclear. The driver assumes a single Tx/Rx queue pair in several fields and callbacks; increasing queue count would require broad changes beyond this header.

## Test/Build Signals
Build failures will expose missing prototypes, renamed fields, or descriptor type mismatches. Runtime signals include stable open/close, reset, NAPI, ethtool stats, VLAN filter handling, MTU changes, and Tx/Rx traffic with adaptive interrupt moderation enabled.

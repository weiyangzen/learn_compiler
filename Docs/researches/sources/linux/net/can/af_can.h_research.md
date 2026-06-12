# Research: sources/linux/net/can/af_can.h

## Purpose
`af_can.h` is the private header for PF_CAN core receive dispatch and statistics. It defines the receiver node shape used by `af_can.c` and proc/stat structures consumed by the CAN namespace support.

## Important APIs/data structures
- `struct receiver` stores a CAN id/mask subscription, callback, callback data, optional socket owner, match count, identity string, hlist node, and RCU head.
- `struct can_pkg_stats` tracks aggregate RX/TX frame counts, match counts, rates, maxima, and delta counters.
- `struct can_rcv_lists_stats` tracks receive-list population and reset timestamps.
- Declared functions `can_init_proc()`, `can_remove_proc()`, and `can_stat_update()` connect the core to procfs/stat maintenance.

## Control flow
There is no executable flow in this header. The structures are allocated and linked by `af_can.c`, then observed by receive filtering, procfs, and timer-driven statistics updates.

## Dependencies
The header depends on `linux/skbuff.h`, `linux/netdevice.h`, `linux/list.h`, `linux/rcupdate.h`, and `linux/can.h`. It assumes callers use kernel RCU and hlist conventions for receiver lifetime.

## Integration points
`af_can.c` includes this header to allocate receivers and per-net stats. The procfs implementation referenced by the prototypes reads and updates these same stats, making this header the local contract between core dispatch and diagnostics.

## Risks
`struct receiver` embeds callback pointers and RCU state, so incorrect lifetime handling can cause use-after-free in receive callbacks. Stats are a mix of atomic and plain fields; code updating plain fields must respect the timer/proc access pattern.

## Test/build signals
Build signals are compile-time consistency with `af_can.c` and proc support. Runtime signals include proc entries showing receive-list counts and package rates when procfs/stat timers are enabled.

# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_hw_counters.h

## Purpose
`rxe_hw_counters.h` declares RXE counter IDs and the RDMA hardware statistics hooks.

## Important APIs/Data Structures
The `enum rxe_counters` enumerates all RXE software counters and ends with `RXE_NUM_OF_COUNTERS`. It declares `rxe_ib_alloc_hw_port_stats` and `rxe_ib_get_hw_stats`.

## Control Flow
There is no runtime control flow. The enum values index both `rxe_counter_descs` and `struct rxe_dev::stats_counters`.

## Dependencies
The header depends on RDMA device and stats types available through including `rxe.h` or related headers in users.

## Integration Points
Counter increment sites across RXE use these enum values. Device ops use the declared functions to expose stats to RDMA core.

## Risks
Adding a counter requires updating both the enum and descriptor array, as noted by the comment. Reordering values changes the meaning of persisted or scripted stat indexes.

## Test/Build Signals
Compile-time `BUILD_BUG_ON` in `rxe_hw_counters.c` catches count mismatches. Runtime stats queries validate that each enum has a visible name and value.

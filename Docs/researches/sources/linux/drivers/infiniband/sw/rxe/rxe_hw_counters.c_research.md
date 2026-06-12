# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_hw_counters.c

## Purpose
`rxe_hw_counters.c` exposes RXE software counters through the RDMA hardware statistics interface.

## Important APIs/Data Structures
It defines `rxe_counter_descs`, `rxe_ib_get_hw_stats`, and `rxe_ib_alloc_hw_port_stats`. Counter names include packet counts, duplicate/out-of-sequence requests, RNR and sequence errors, retry errors, send errors, link down events, and RDMA send/receive counts.

## Control Flow
Allocation returns an RDMA stats structure sized to the descriptor array. Stats retrieval validates `port` and `stats`, then copies atomic64 counter values from `struct rxe_dev::stats_counters` into the RDMA stats buffer and returns the number of counters.

## Dependencies
The file depends on RXE device definitions, `rxe_hw_counters.h`, RDMA stats allocation helpers, and atomic64 counter storage.

## Integration Points
RXE operation paths increment these counters, and IB core queries them through device ops registered elsewhere. The descriptor array must match `enum rxe_counters`.

## Risks
Counter enum and descriptor array drift is guarded by a `BUILD_BUG_ON` in allocation, but name/order changes still affect userspace monitoring. The function rejects port zero but otherwise does not validate a single-port range beyond caller expectations.

## Test/Build Signals
Build success validates descriptor count. Runtime signals include `rdma statistic` or equivalent RDMA stats reads showing counters changing under traffic, retry, RNR, and link-down scenarios.

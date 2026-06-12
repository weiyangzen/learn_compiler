# Research: sources/linux/include/rdma/rdma_counter.h

## Purpose
This header defines RDMA counter objects and APIs for automatic and manual counter binding, hardware-stat querying, and per-port counter mode control.

## Important APIs/Data Structures
Important structures are `auto_mode_param`, `rdma_counter_mode`, `rdma_port_counter`, and `rdma_counter`. APIs include `rdma_counter_init`, `rdma_counter_release`, `rdma_counter_set_auto_mode`, QP auto bind/unbind, stats query, hardware-stat value lookup, bind/unbind by QPN, counter allocation, mode retrieval, and `rdma_counter_modify`.

## Control Flow
During device setup, the counter subsystem is initialized per device and released on teardown. Per-port modes determine whether QPs are auto-bound. Users or netlink handlers can bind QPNs to existing or newly allocated counters, query stats, modify enabled hardware stat indexes, and unbind when no longer needed.

## Dependencies
It depends on mutexes, PID namespaces, RDMA restrack, RDMA netlink counter enums, `struct rdma_hw_stats`, and provider counter callbacks in `ib_device_ops`.

## Integration Points
`ib_qp` carries a pointer to its bound `rdma_counter`, and `ib_device_ops` provides driver allocation, update, bind, unbind, and deallocation hooks. Netlink exposes the mode and binding operations to userspace RDMA tooling.

## Risks
Counter lifetimes combine krefs, QP binding, restrack exposure, and driver hardware resources. Incorrect unbind behavior can leak counters or leave QPs bound to stale IDs. Auto mode changes must serialize with QP creation and binding to avoid inconsistent accounting.

## Test/Build Signals
Signals include RDMA netlink counter command builds, `rdma stat` output, automatic QP binding by mode/mask, manual bind/unbind by QPN, hardware-stat query/update paths, counter disable/enable operations, and device teardown with active counters.

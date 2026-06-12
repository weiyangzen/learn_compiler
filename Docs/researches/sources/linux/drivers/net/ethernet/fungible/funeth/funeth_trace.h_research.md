# Research: sources/linux/drivers/net/ethernet/fungible/funeth/funeth_trace.h

## Purpose
`funeth_trace.h` defines tracepoints for Fungible Ethernet Tx enqueue, Tx reclaim, and Rx completion processing. These tracepoints provide low-overhead observability into queue index, descriptor index, packet length, gather-list count, hardware head, hash, and classification vector values.

## Important APIs/Data Structures
- `TRACE_EVENT(funeth_tx)` records Tx queue id, packet length, SQE index, gather-list entry count, and netdev name.
- `TRACE_EVENT(funeth_tx_free)` records Tx queue id, SQE index, number of SQEs freed, hardware head, and netdev name.
- `TRACE_EVENT(funeth_rx)` records Rx queue id, CQ head, number of RQEs/fragments, packet length, packet hash, classification vector, and netdev name.
- The header includes `funeth_txrx.h` for `struct funeth_txq` and `struct funeth_rxq` fields.

## Control Flow
The header is declarative. `funeth_rx.c` defines `CREATE_TRACE_POINTS` before including it, causing the tracepoint definitions to be emitted once. Tx and Rx code call the generated `trace_funeth_tx()`, `trace_funeth_tx_free()`, and `trace_funeth_rx()` functions at packet enqueue, reclaim, and receive handoff points.

## Dependencies
- Linux tracepoint infrastructure from `<linux/tracepoint.h>`.
- `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE funeth_trace` are set so the kernel trace build system can find the header.
- Depends on netdev name and queue fields remaining valid at trace call time.

## Integration Points
- `funeth_tx.c` emits `funeth_tx` when descriptors are written and `funeth_tx_free` when descriptors are reclaimed or XDP frames are cleaned.
- `funeth_rx.c` emits `funeth_rx` after metadata is attached and before GRO delivery.
- Userspace can consume events through ftrace/perf tracepoint mechanisms.

## Risks
- Tracepoint field expressions dereference queue and netdev pointers; callers must only trace while queue objects are alive.
- Changing struct field names in `funeth_txrx.h` requires corresponding tracepoint updates.
- Trace output must remain stable enough for diagnostics; renaming events or fields can break local tooling.

## Test/Build Signals
- Kernel build should generate tracepoint code only once through `CREATE_TRACE_POINTS`.
- Enabling `funeth:*` trace events while sending/receiving traffic should produce Tx, Tx-free, and Rx records.
- Compile failures will catch most mismatches between tracepoint declarations and queue struct fields.

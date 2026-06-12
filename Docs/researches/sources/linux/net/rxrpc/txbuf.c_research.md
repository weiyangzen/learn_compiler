# Research: sources/linux/net/rxrpc/txbuf.c

## Purpose
This file manages RxRPC transmit-buffer allocation, tracing, and lifetime. It constructs DATA txbufs with packet headers and payload space, then provides reference-style put/free helpers.

## Important APIs/Data Structures
- `rxrpc_alloc_data_txbuf()` allocates a `struct rxrpc_txbuf` plus data storage.
- `rxrpc_see_txbuf()` emits trace information without changing ownership.
- `rxrpc_put_txbuf()` decrements the txbuf refcount and frees at zero.
- `rxrpc_free_txbuf()` releases the allocation.
- `rxrpc_txbuf_debug_ids` assigns debug IDs for tracing.

## Control Flow
Allocation sizes the object as the txbuf header plus requested payload, capped by `call->conn->security->max_data_size`, initializes debug/reference fields, fills RxRPC wire header fields from the call, sets offsets/space, and traces allocation. Put decrements `txb->ref` and invokes free when the last reference is dropped.

## Dependencies
The file depends on RxRPC call/connection fields, the selected security class data-size limit, kernel allocation helpers, atomic counters, refcount operations, and RxRPC txbuf tracepoints.

## Integration Points
`sendmsg.c` uses this allocation path indirectly through security callbacks and then queues txbufs for the I/O transmit path. Security modules may size or secure buffers based on fields initialized here.

## Risks
Header fields must match call identifiers and packet sequence expectations. Payload sizing must respect security overhead and maximum data size. Refcount imbalance would leak txbufs or free queued buffers prematurely.

## Test/Build Signals
Build is covered by AF_RXRPC. Runtime validation should inspect txbuf trace balance, DATA header correctness, max-fragment sizing under different security classes, and final free after ack/abort teardown.

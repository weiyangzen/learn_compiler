# Research: sources/linux/net/rxrpc/ar-internal.h

## Purpose

`ar-internal.h` is the private contract for the AF_RXRPC implementation. It gathers the subsystem's internal structures, state enums, inline helpers, exported cross-file prototypes, debug assertions, and trace-facing constants so the rxrpc implementation files can share one consistent model of sockets, local endpoints, peers, connections, calls, packet metadata, security modules, transmit queues, timers, and congestion state.

## Important APIs and Data Structures

- `struct rxrpc_net` stores per-network-namespace state: active call and connection lists, service connection reaper, local endpoint hash, peer hash and keepalive buckets, and rx/tx statistics.
- `struct rxrpc_sock` extends `struct sock` and owns the local endpoint, service backlog, out-of-band queues, socket call lists, user-ID rbtree, keys, service IDs, and service upgrade parameters.
- `struct rxrpc_backlog` is the service-side preallocation ring for incoming peers, connections, and calls.
- `struct rxrpc_local` represents a UDP endpoint and its I/O thread, rx queue, attend queues, client bundle tree, client call queue, service socket, and transmit scratch buffers.
- `struct rxrpc_peer` represents a remote endpoint and holds service connections, error targets, keepalive state, path-MTU discovery state, cached RTT/RTO, and congestion slow-start threshold.
- `struct rxrpc_bundle` groups client connections by local/peer/key/security/service parameters and tracks waiting calls plus available channels.
- `struct rxrpc_connection` models a protocol connection with four channels, security state, event queues, timers, cached final ACK/ABORT data, serial counters, PMTU probe state, and service/client identity.
- `struct rxrpc_call` is the main call object, combining socket ownership, timers, Tx/Rx queues, SACK state, RTT samples, congestion control, RACK-TLP state, and completion information.
- `struct rxrpc_security` is the pluggable security interface used by `insecure.c`, `rxkad.c`, and `rxgk.c`.
- `struct rxrpc_txbuf`, `struct rxrpc_txqueue`, `struct rxrpc_ack_summary`, and `struct rxrpc_send_data_req` describe outbound DATA buffers, per-segment ACK/loss metadata, ACK processing summaries, and output requests.
- Inline helpers include `rxrpc_to_server()`, `rxrpc_to_client()`, `rxrpc_get_next_serial()`, `rxrpc_call_state()`, `rxrpc_call_is_complete()`, sequence comparisons, `rxrpc_queue_rx_call_packet()`, and Tx window/in-flight calculations.

## Control Flow

This header does not execute a top-level flow, but it defines the flow boundaries used by the implementation. UDP input is queued to `rxrpc_io_thread()`, parsed into `rxrpc_skb_priv`, and dispatched to connection or call handlers. Calls move through `enum rxrpc_call_state` from preallocation or client connection wait to request/reply phases and finally `RXRPC_CALL_COMPLETE`. Connections move through `enum rxrpc_conn_proto_state` from unused/preallocated/unsecured to client or service state, or to aborted. Event bits on calls and connections drive delayed ACKs, initial pings, challenge generation, abort propagation, retransmission, and final ACK processing.

The header also defines the memory-ordering contract for call state transitions. `rxrpc_set_call_state()` uses `smp_store_release()` so completion fields are visible before `RXRPC_CALL_COMPLETE`, while `rxrpc_call_state()` uses `smp_load_acquire()` before readers inspect completion data. Connection abort checks use a similar acquire pattern via `rxrpc_is_conn_aborted()`.

## Dependencies

The file depends on kernel networking, sockets, net namespaces, keys, atomics, seqlocks, min/max RTT helpers, tracepoints from `trace/events/rxrpc.h`, and protocol definitions from `protocol.h`. It declares integration with nearly every AF_RXRPC implementation unit, including call acceptance, call events, call objects, call state, client and service connections, packet input, RACK/TLP, I/O thread, keys, local/peer/object management, output, recvmsg/sendmsg, security, skbuffs, proc, sysctl, stats, and txbuf handling.

## Integration Points

`ar-internal.h` is included by the listed implementation files and is their shared ABI. It connects socket-facing code to call lifecycle functions, packet input to connection lookup, security modules to packet verification and challenge/response handling, output code to Tx buffers and serial allocation, and namespace teardown to call/connection/peer/local destruction. Public kernel-facing exports declared here include service preallocation, call security query, kernel accept charging, null key creation, and server data key creation.

## Risks

The highest risk is changing a field, enum, flag, or helper without preserving its concurrency semantics. Many fields are read locklessly by the I/O thread, timers, recvmsg/sendmsg paths, RCU lookups, and workqueue callbacks. Sequence comparison helpers must handle wraparound correctly. Call and connection completion ordering must not be weakened. The `sk_buff::cb` footprint of `struct rxrpc_skb_priv` is constrained by the skb control buffer size. Tx queue bitmaps depend on `RXRPC_NR_TXQUEUE == BITS_PER_LONG` and matching sequence-to-index calculations. Security callbacks must remain complete enough for all registered security classes.

## Test and Build Signals

Build coverage should include `CONFIG_AF_RXRPC`, `CONFIG_RXKAD`, `CONFIG_AF_RXRPC_IPV6`, `CONFIG_SYSCTL`, debug tracing, and optional loss/delay injection because this header gates many conditional paths. Runtime signals include clean rxrpc module initialization, no structure-size warnings for skb control data, valid `/proc/net/rxrpc` state display, successful call setup/teardown, correct connection reuse/reaping, no lockdep or KCSAN reports around state reads, and no refcount leaks during namespace teardown.

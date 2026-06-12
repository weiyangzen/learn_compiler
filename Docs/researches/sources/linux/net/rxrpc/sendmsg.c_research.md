# Research: sources/linux/net/rxrpc/sendmsg.c

## Purpose
This file implements AF_RXRPC transmit-side `sendmsg()` behavior. It turns userspace control messages or in-kernel service calls into RxRPC call creation, DATA packet buffering, abort requests, timeout updates, and final transmit completion notification.

## Important APIs/Data Structures
- `rxrpc_do_sendmsg()` is the socket send entry for userspace.
- `rxrpc_kernel_send_data()`, `rxrpc_kernel_abort_call()`, and `rxrpc_kernel_set_tx_length()` are exported service-facing helpers.
- `rxrpc_send_data()` is the central data-copy and transmit-queue routine.
- `rxrpc_propose_abort()` records a lockless abort request on `struct rxrpc_call`.
- `struct rxrpc_send_params` carries parsed cmsg data: user call ID, command, abort code, timeout values, exclusive/upgrade flags, and total Tx length.
- `struct rxrpc_txbuf` and `struct rxrpc_txqueue` form the packetized send queue.

## Control Flow
`rxrpc_do_sendmsg()` parses SOL_RXRPC control messages, handles charge-accept requests, finds an existing call by user ID, or creates a new client call from `msg_name`. It then applies optional timeout metadata and dispatches either abort or data sending. `rxrpc_send_data()` waits for connection/security readiness, checks call state and declared Tx length, allocates queue segments, copies iterator data into txbufs, secures full/final packets, queues them, and waits for Tx-window space when necessary. Final packets set `RXRPC_CALL_TX_NO_MORE`, notify the caller, and poke the I/O side.

## Dependencies
The file depends on RxRPC internals from `ar-internal.h`, socket locking, wait queues, skbuff/iterator helpers, security class callbacks, and exported AF_RXRPC interfaces. It also uses memory barriers around abort and send-top publication.

## Integration Points
It integrates with client call creation, peer lookup, connection security setup, call poking, tracing, timeout timers, and kernel consumers such as AFS that use exported RxRPC send APIs.

## Risks
Correctness depends on call state checks, socket/call lock handoff, interruptibility behavior, Tx-window accounting, and preserving total-length promises. Misordered queue publication or missed lock reacquisition could expose incomplete txbufs or deadlock senders.

## Test/Build Signals
Build coverage comes from `CONFIG_AF_RXRPC`. Runtime signals include RxRPC tracepoints for aborts, txqueue events, timers, and send errors. Useful tests exercise userspace `sendmsg()` cmsg validation, MSG_MORE/final-packet behavior, abort paths, wait/interruption handling, and kernel-send wrappers.

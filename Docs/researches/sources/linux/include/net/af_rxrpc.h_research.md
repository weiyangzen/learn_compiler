# Research: sources/linux/include/net/af_rxrpc.h

## Purpose
This header defines the in-kernel RxRPC service interface used by kernel clients such as AFS. It exposes call creation, send/receive, abort/shutdown, peer lookup, notifications, security-key configuration, accept precharging, out-of-band challenge handling, and security challenge response helpers.

## Important APIs and Data Structures
`enum rxrpc_interruptibility` controls how waits for call slots can be interrupted. `enum rxrpc_oob_type` identifies out-of-band messages, currently security challenges. `struct rxrpc_kernel_ops` supplies application callbacks for new calls, discarded calls, user attachment, and OOB notifications. Function pointer types define receive and end-transmit callbacks. APIs include `rxrpc_kernel_begin_call()`, send/receive helpers, abort/shutdown/put, peer lookup/ref/data access, remote address queries, RTT query, accept charging, tx-length setting, life checks, socket security setters, OOB dequeue/query/free, challenge rejection, rxkad/rxgk challenge response, and call-security query.

## Control Flow
A kernel service configures notifications on an RxRPC socket, optionally precharges accept slots, begins or receives calls, sends and receives data through call handles, and eventually shuts down/puts calls. Security challenges may arrive as OOB skbs; the application dequeues, inspects, rejects, or responds to them through rxkad/rxgk helpers.

## Dependencies
The header depends on RxRPC uAPI address/security definitions, ktime, sockets, sk_buffs, keys, crypto/security-specific buffers, and opaque RxRPC internal call/peer objects implemented elsewhere.

## Integration Points
It integrates the AF_RXRPC socket implementation with in-kernel consumers, authentication keyrings, peer management, trace/debug ids, and challenge-response security modules.

## Risks
Call and peer references must be released with the matching put helpers. Interruptibility choice affects cancellation semantics and deadlock behavior. OOB challenge skbs require explicit free/reject/respond handling. Security-level and keyring configuration must occur before relying on authenticated calls.

## Test and Build Signals
Build coverage requires AF_RXRPC and relevant security modules. Runtime signals include client/server call establishment, callbacks firing for new calls and receive events, partial and complete data receive paths, abort propagation, peer lookup/refcount balance, challenge-response success/failure, and socket security option enforcement.

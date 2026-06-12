# Research: sources/linux/drivers/xen/pvcalls-back.c

## Purpose
This file implements the Xen PV Calls backend driver. It accepts frontend socket commands over a Xenbus command ring, creates host TCP sockets, maps per-connection data rings, and proxies stream data between frontend rings and Linux networking sockets.

## Important APIs and Data Structures
The module registers `pvcalls_back_driver` as a Xenbus backend for `"pvcalls"`. `struct pvcalls_fedata` tracks one frontend connection, command ring, event channel, active socket list, and passive socket radix tree. `struct sock_mapping` represents active connected sockets with grant-mapped data rings and per-socket I/O workqueues. `struct sockpass_mapping` represents bound/listening sockets and stores one in-flight accept or poll request. Command handlers include socket, connect, bind, listen, accept, poll, and release handlers.

## Control Flow
Probe publishes version, max ring order, and supported function-call mode to xenstore, then waits. When the frontend reaches initialized/connected states, `backend_connect()` reads ring-ref and event-channel, maps the command ring, binds a late-EOI IRQ, and adds frontend state. IRQ handling drains frontend requests through `pvcalls_back_work()` and dispatches each command. Connect and accept create active mappings, map grant references, bind per-connection event channels, and queue I/O workers. Data-ready socket callbacks schedule ring filling; data-ring IRQs schedule writes from frontend to socket. Disconnect/release restores socket callbacks, unmaps rings, unbinds IRQs, destroys workqueues, and drops sockets.

## Dependencies
The backend depends on Xenbus, Xen event channels, grant-table mapping, Xen PV Calls ring definitions, Linux socket/INET helpers, kthreads/workqueues, radix trees, semaphores, wait paths, and network socket callbacks.

## Integration Points
It is the peer of `pvcalls-front.c`; both must agree on protocol version, ring order, command IDs, response semantics, and data ring layout. It integrates with Xenbus state transitions, Linux TCP sockets via `inet_*` helpers, and socket callbacks via `sk_user_data`, `sk_data_ready`, and `sk_state_change`.

## Risks
The current backend intentionally supports only one in-flight accept or poll per passive socket. Active socket teardown races with queued I/O workers and socket callbacks, so callback restoration and release flags are critical. Ring indexes require memory barriers and late-EOI handling to avoid lost notifications or spurious interrupt storms. Mapping frontend-provided grant refs and ring orders requires strict validation. Error paths in `pvcalls_new_active_socket()` must avoid list deletion before list insertion and must fully unmap partial setup.

## Test and Build Signals
Build requires Xenbus, grant table, event channel, and networking support. Runtime signals include Xenbus publication of `"versions"`, `"max-page-order"`, and `"function-calls"`, successful frontend connection, TCP connect/bind/listen/accept behavior, bidirectional stream transfer through data rings, correct nonblocking accept/poll behavior, and clean disconnect with no stale socket callbacks or grant mappings.

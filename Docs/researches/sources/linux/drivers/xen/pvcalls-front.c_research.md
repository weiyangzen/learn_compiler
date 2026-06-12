# Research: sources/linux/drivers/xen/pvcalls-front.c

## Purpose
This file implements the Xen PV Calls frontend driver and exports socket-operation helpers that present AF_INET stream sockets through a Xen backend. It sends socket control commands on a shared command ring and uses per-connection grant-shared data rings for send and receive traffic.

## Important APIs and Data Structures
Exported APIs include `pvcalls_front_socket()`, `connect()`, `bind()`, `listen()`, `accept()`, `sendmsg()`, `recvmsg()`, `poll()`, and `release()`. `struct pvcalls_bedata` stores the frontend command ring, grant ref, IRQ, socket mappings, request waitqueue, and response slots. `struct sock_mapping` is stored in `sock->sk->sk_send_head` and represents either an active socket with data ring, event channel, and mutexes, or a passive socket with bind/listen state and accept/poll flags.

## Control Flow
Probe validates backend version and feature keys, allocates the command ring, grants it to the backend, binds the event channel, writes `version`, `ring-ref`, and `port` to xenstore, then enters `Initialised`. Socket operations allocate mappings, reserve a command-ring request under `socket_lock`, notify the backend, and wait for the matching response slot. Active connect/accept paths allocate a data interface page plus flexible ring pages, grant them, and bind a connection IRQ. Send and receive copy between `iov_iter` data and ring buffers with memory barriers. Release sends `PVCALLS_RELEASE`, waits for response, wakes blocked waiters, spins until per-socket refcount users leave, then frees mappings.

## Dependencies
The frontend depends on Xenbus, grant tables, event channels, Xen PV Calls ring definitions, Linux socket structures, poll/waitqueue APIs, mutexes, atomics, and networking protocol registration for accepted sockets.

## Integration Points
The exported functions are consumed by the Xen PV Calls socket family layer. The driver connects to the `pvcalls-back.c` backend through Xenbus and the PV Calls ABI. Linux socket state is bridged through `sock->sk->sk_send_head`, and accepted sockets are allocated with the local `pvcalls_proto`.

## Risks
Only one front/back connection is supported globally. Reusing `sk_send_head` is fragile if normal socket code ever expects it for these sockets. Accept and poll allow only one in-flight passive operation and depend on carefully ordered flag updates. Release and remove paths busy-wait on atomic refcounts, so leaks or missed decrements can hang teardown. Ring index/barrier mistakes can corrupt stream data or lose readiness. Some bind error handling sets passive status and returns success even after reading backend `ret`, which is a behavior worth checking against callers.

## Test and Build Signals
Build requires Xen PV Calls frontend support, Xenbus, grants, events, and networking. Runtime signals include frontend Xenbus connection, socket/connect/bind/listen/accept round trips, blocking and nonblocking send/receive semantics, poll readiness for passive and active sockets, correct cleanup on backend close, and grant/event-channel release after socket close.

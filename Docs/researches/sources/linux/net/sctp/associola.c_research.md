# Research: sources/linux/net/sctp/associola.c

## Purpose
`associola.c` implements the SCTP association abstraction. It creates, initializes, updates, migrates, references, tears down, and searches association state, including transports, timers, bind addresses, receive/send windows, AUTH state, ASCONF queues, and path selection.

## Important APIs/Data Structures
The primary data structure is `struct sctp_association`, initialized by `sctp_association_init()` and allocated by `sctp_association_new()`. It embeds the common endpoint base, bind address, timers, input/output/ULP queues, stream state, peer transport list, congestion/path state, authentication key state, rwnd state, ASCONF tracking, and association ID.

Important public functions include `sctp_association_new()`, `sctp_association_free()`, `sctp_assoc_add_peer()`, `sctp_assoc_rm_peer()`, `sctp_assoc_set_primary()`, `sctp_assoc_update()`, `sctp_assoc_migrate()`, `sctp_assoc_lookup_paddr()`, `sctp_assoc_lookup_tsn()`, `sctp_assoc_update_retran_path()`, `sctp_assoc_choose_alter_transport()`, `sctp_assoc_update_frag_point()`, `sctp_assoc_set_pmtu()`, `sctp_assoc_rwnd_increase()`, `sctp_assoc_rwnd_decrease()`, `sctp_assoc_set_bind_addr_from_ep()`, `sctp_assoc_set_bind_addr_from_cookie()`, `sctp_assoc_set_id()`, and ASCONF ack/cache helpers.

## Control Flow
Creation copies socket and endpoint defaults into the association, takes references on the endpoint and socket, initializes timers, receive window, TSNs, stream queues, input/output/ULP queues, bind address, peer defaults, AUTH shared keys, and random AUTH parameters. Failure unwinds stream, socket, and endpoint references.

Freeing marks the association dead, detaches it from the endpoint list, updates accept backlog for TCP-style listeners, frees outqueue/ulpq/inq/tsnmap/streams/bind addresses, deletes timers with matching reference drops, releases peer cookie/AUTH material, unhashes and frees transports, tears down ASCONF state, destroys copied AUTH keys, releases the association shared key, and drops the final reference. The final destroy path verifies death, drops endpoint/socket references, removes the association ID, warns on remaining receive memory, and frees via RCU.

Peer management adds transports with duplicate detection, state initialization, socket option propagation, path selection, and transport hashing. Removing a peer updates primary/active/retrans/last-data paths, migrates transmitted chunks to an active transport, resets affected chunk transport pointers, notifies userspace, and frees the transport.

## Dependencies
This file depends on SCTP endpoint, socket, transport, outqueue, inqueue, ulpqueue, stream, AUTH, bind address, state machine, timer, and notification APIs. It includes `<net/sctp/sctp.h>` and `<net/sctp/sm.h>`, plus IPv6 and kernel memory/timer primitives.

## Integration Points
Associations are owned by endpoints and sockets, discovered through transport hash tables, processed by `sctp_assoc_bh_rcv()` via the SCTP state machine, and exposed to diagnostics and socket APIs through IDs and lists. The file integrates with AUTH (`sctp_auth_asoc_copy_shkeys()`), ASCONF, PR-SCTP, reconf, stream scheduling, PMTU/fragmentation logic, and ULP event notifications.

## Risks
Association lifetime is reference-counted and timer-dependent; missed holds or puts around timers/transports can leak or free live objects. Transport removal mutates several path pointers and retransmission lists, so path failover bugs can strand chunks. Receive-window accounting uses socket/association memory policy and must not underflow. Migration between sockets changes ownership boundaries and requires lock/refcount discipline. AUTH and ASCONF teardown must clear sensitive or queued state without racing state-machine work.

## Test/Build Signals
Build signals are successful SCTP core linking. Runtime signals include association create/free under normal handshake and abort paths, multihoming add/remove peer tests, primary path switching, retransmission path election, socket peeloff/migration, PMTU changes, rwnd growth/shrink, AUTH-enabled association setup, ASCONF queue cleanup, and association ID allocation/removal.

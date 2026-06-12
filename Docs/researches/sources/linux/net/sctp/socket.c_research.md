# Research: sources/linux/net/sctp/socket.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_cfeda64e2a30_0001: lines 1-9374
- chunk_3b5039430350_0002: lines 9375-9729

## Synthesized Findings

### chunk_cfeda64e2a30_0001 lines 1-9374

# Chunk Research: chunk_cfeda64e2a30_0001

Source path: `sources/linux/net/sctp/socket.c`  
Line range: 1-9374

## Scope Notes

This chunk covers almost all of the Linux SCTP socket-layer implementation in `net/sctp/socket.c`, from includes and forward declarations through bind/connect/send/receive, socket options, lifecycle hooks, endpoint/transport traversal helpers, port binding, listen/poll, CMSG parsing, datagram receive waiting, and send/receive buffer accounting. The chunk ends inside `sctp_wait_for_connect()`, so that function's complete wait-state behavior is a cross-chunk reference.

## APIs And Entry Points Visible

- Socket operation entry points: `sctp_bind()`, `sctp_bind_add()`, `sctp_inet_connect()`, `sctp_close()`, `sctp_sendmsg()`, `sctp_recvmsg()`, `sctp_accept()`, `sctp_ioctl()`, `sctp_init_sock()`, `sctp_destroy_sock()`, `sctp_shutdown()`, `sctp_inet_listen()`, `sctp_poll()`, `sctp_disconnect()`, `sctp_hash()`, and `sctp_unhash()`.
- Exported/helper APIs used by other SCTP or proc paths: `sctp_id2assoc()`, `sctp_asconf_mgmt()`, `sctp_get_sctp_info()`, `sctp_transport_walk_start()`, `sctp_transport_walk_stop()`, `sctp_transport_get_next()`, `sctp_transport_get_idx()`, `sctp_for_each_endpoint()`, `sctp_transport_lookup_process()`, `sctp_transport_traverse_process()`, `sctp_skb_recv_datagram()`, `sctp_sock_rfree()`, `sctp_data_ready()`, `sctp_write_space()`, and `sctp_put_port()`.
- Socket option dispatchers: `sctp_setsockopt()` and `sctp_getsockopt()` route `SOL_SCTP` options to many focused helpers and delegate non-SCTP levels to the protocol-family `af->setsockopt()` / `af->getsockopt()`.
- SCTP extension helpers: bindx/connectx, peeloff, ASCONF address add/delete, stream reset/add-streams, authentication key/chunk controls, PR-SCTP defaults/status, stream scheduler controls, UDP encapsulation, PLPMTUD probe interval, partial delivery, event subscription, interleaving, ECN, ASCONF, AUTH, PF exposure, address thresholds, and peer address parameters.
- Internal accounting/wait helpers: `sctp_wspace()`, `sctp_set_owner_w()`, `sctp_clear_owner_w()`, `sctp_wfree()`, `sctp_wait_for_sndbuf()`, `sctp_wait_for_packet()`, `__sctp_write_space()`, `sctp_wake_up_waiters()`, and the visible beginning of `sctp_wait_for_connect()`.

## Control Flow

- Address validation flows through `sctp_sockaddr_af()` and `sctp_verify_addr()`, which enforce minimum sockaddr length, protocol-family support, IPv4-mapped IPv6 policy, address validity, and send/bind verification hooks.
- Bind path:
  - `sctp_bind()` locks the socket and rejects double bind at the endpoint port level.
  - `sctp_do_bind()` validates the address, enforces privileged port capability, checks same-port and duplicate-address rules, reserves a port through `sctp_get_port_local()`, initializes auto-ASCONF if this is the first port, appends the bind address, and mirrors the chosen port/address into `inet_sk` / protocol-family socket fields.
  - `sctp_bindx_add()` iterates a packed sockaddr array, binding each address and rolling back with `sctp_bindx_rem()` on failure.
  - `sctp_bindx_rem()` deletes addresses while preserving at least one bound address and rolls back with `sctp_bindx_add()` on partial failure.
- ASCONF flow:
  - `sctp_send_asconf()` enforces only one outstanding ASCONF per association by queueing later chunks on `addip_chunk_list`.
  - Add-IP and delete-IP helpers iterate endpoint associations, skip peers without capability or with disabled parameter masks, build ASCONF chunks, update bind-address state, reset transport route/PMTU/congestion state where necessary, and dispatch through `sctp_send_asconf()`.
  - `sctp_asconf_mgmt()` is a one-address management bridge for automatic address events.
- Connect flow:
  - `__sctp_connect()` rejects already connected/listening states, validates the first peer address, creates a new association with `sctp_connect_new_asoc()`, parses additional packed peer addresses with same-port enforcement, optionally assigns an association id, triggers `sctp_primitive_ASSOCIATE()`, records default peer fields in the socket, and waits via `sctp_wait_for_connect()`.
  - `sctp_connect_new_asoc()` autobinds if needed, creates an association, derives bind addresses from the endpoint, adds the initial peer transport, and applies optional `SCTP_INIT` CMSG values.
  - `sctp_sendmsg_new_asoc()` performs sendmsg-initiated association creation and can parse `SCTP_DSTADDRV4` / `SCTP_DSTADDRV6` CMSGs to add further peers.
- Send flow:
  - `sctp_sendmsg_parse()` normalizes deprecated `SCTP_SNDRCV`, `SCTP_SNDINFO`, `SCTP_PRINFO`, and validates EOF/ABORT/address-override semantics.
  - `sctp_sendmsg()` resolves destination by msg name or assoc id, handles `SCTP_SENDALL` over UDP-style sockets, creates a new association when needed, applies association defaults, and calls `sctp_sendmsg_to_asoc()`.
  - `sctp_sendmsg_to_asoc()` validates stream and fragmentation limits, syncs PMTU, prunes PR-SCTP data if possible, waits for sndbuf space, starts closed associations, builds `sctp_datamsg` chunks from the user iterator, attaches write ownership/destructors, and dispatches `sctp_primitive_SEND()`.
  - EOF and ABORT special sends are handled in `sctp_sendmsg_check_sflags()` via `sctp_primitive_SHUTDOWN()` or `sctp_primitive_ABORT()`.
- Receive flow:
  - `sctp_recvmsg()` handles error queues, busy polling, TCP-style connection-state checks, blocking/peeking through `sctp_skb_recv_datagram()`, copies data, fills cmsgs/name fields, emits notification and rcv/nxt/sndrcv metadata according to subscriptions, manages `MSG_EOR`, and either frees the event or pushes partially-read skb data back to the queue.
  - `sctp_skb_pull()` recursively consumes bytes across skb frag lists for partial receive.
  - `sctp_wait_for_packet()` sleeps on `sk_sleep(sk)` until data, error, shutdown, association/listen availability, timeout, or signal.
- Lifecycle flow:
  - `sctp_init_sock()` initializes SCTP socket defaults, endpoint state, event subscriptions, timers, association parameters, PMTU/heartbeat/SACK defaults, partial-delivery state, and object/protocol counters.
  - `sctp_close()` marks shutdown/closing, purges receive queues, aborts if unread data or zero linger requires it, otherwise initiates graceful shutdown on every association, optionally waits for close on TCP-style sockets, then releases the socket under the SCTP address workqueue lock.
  - `sctp_destroy_sock()` removes auto-ASCONF list membership, frees the endpoint, and decrements counters.
  - `sctp_clone_sock()` creates accepted or peeled-off sockets, copies address/options/security context, creates a new endpoint, and delegates association transfer to `sctp_sock_migrate()` outside this chunk.
- Listen/accept flow:
  - `sctp_listen_start()` autobinds or reserves the bound port, sets backlog, and hashes the endpoint.
  - `sctp_inet_listen()` validates state, disallows peeled-off sockets, supports `backlog == 0` as listen disable, and updates/restarts listening.
  - `sctp_accept()` waits for an association in the endpoint list and clones it into a TCP-style accepted socket.
- Option flow:
  - Setsockopt copies bounded user data into kernel memory once, locks the socket, then dispatches by option.
  - Getsockopt reads `optlen`, locks the socket, then copies requested state out; special options such as peeloff/connectx3 allocate fds or initiate connect-like behavior.
  - Many option helpers accept association ids and follow the same pattern: resolve specific association, reject invalid UDP-style ids, map TCP-style unspecified operations to future-association defaults, then apply to socket defaults, current associations, all associations, or one transport.
- Port and poll flow:
  - `sctp_get_port_local()` implements SCTP port hash allocation, ephemeral search, conflict checks across bound endpoints and devices, reuse/reuseport fast paths, and bind bucket creation.
  - `sctp_put_port()` removes the socket from the bind bucket and destroys empty buckets.
  - `sctp_poll()` reports accept-readiness for TCP listen sockets, receive/error/hangup readiness, and write readiness with a race breaker after setting async-nospace.

## State And Data Structures

- Global SCTP socket memory/accounting state appears in `sctp_memory_pressure`, `sctp_memory_allocated`, `sctp_memory_per_cpu_fw_alloc`, and exported `sctp_sockets_allocated`.
- Per-socket state is centered on `struct sctp_sock`: endpoint pointer, socket type, default send/receive parameters, init/RTO/association defaults, subscriptions, peer address defaults, auth/asconf/reconf feature enablement, auto-ASCONF list membership, partial-delivery lobby, reuse flag, UDP encapsulation port, scheduler default, and probe interval.
- Endpoint and association state is heavily mutated: `ep->asocs`, `ep->base.bind_addr`, `ep->{asconf,auth,ecn,prsctp,reconf,strreset,intl}_enable`, association default send settings, stream scheduler/ext state, peer transports, outqueue, ULP queues, bind address states, ASCONF pending fields, congestion/PMTU parameters, and PR-SCTP counters.
- Transport state touched includes heartbeat interval/timers, PMTU/PLPMTUD state, flow label, DSCP, encapsulation port, path retransmission thresholds, PF/PS thresholds, SACK delay/frequency, route cache, congestion window, RTO, RTT estimates, and primary path reporting fields.
- Buffer ownership state is explicit:
  - `sctp_set_owner_w()` associates a data chunk skb with the socket, installs `sctp_wfree()`, stores the chunk in `skb_shinfo(...)->destructor_arg`, holds the association/auth key, and charges skb/chunk memory.
  - `sctp_wfree()` reverses accounting, may emit auth-key free notifications, wakes association/socket waiters, and drops references.
  - `sctp_sock_rfree()` handles receive-side accounting for cloned data skbs using `sctp_ulpevent` length.
- Locking state:
  - Public socket operations generally use `lock_sock()`/`release_sock()`.
  - Port hash operations use bind-hash spinlocks with BH disabled.
  - Auto-ASCONF list operations use `net->sctp.addr_wq_lock`.
  - Transport hash walkers use rhashtable iteration under RCU-style start/stop helpers.
  - Send buffer waits release and reacquire the socket lock, so callers revalidate association/socket relationships after sleeping.

## Dependencies

- Linux socket/core networking APIs: `struct sock`, `struct socket`, `inet_sk`, skb queues, poll flags, wait queues, `sk_common_release()`, `sk_clone()`, `sock_*` helpers, memory pressure hooks, busy-poll, and RPS flow tracking.
- SCTP internal modules: endpoint/association/transport lookup and lifetime, state-machine primitives (`ASSOCIATE`, `SEND`, `SHUTDOWN`, `ABORT`, `ASCONF`, heartbeat), bind address management, ULP event creation/freeing, stream scheduler, PR-SCTP pruning/statistics, authentication key/chunk helpers, ASCONF chunk construction, stream reset/add-stream commands, path MTU and route handling, endpoint hashing, and address-family/protocol-family callbacks.
- Net namespace SCTP tunables: default timers, retransmission thresholds, auto-ASCONF policy, UDP encapsulation ports, PF exposure, PLPMTUD probe interval, max burst, max autoclose, and address workqueue/list state.
- Security hooks: `security_sctp_bind_connect()` gates bindx/connectx/sendmsg association creation; `security_sctp_sk_clone()` labels accepted/peeled sockets.
- User-copy and compatibility APIs: `copy_from_user()`, `copy_to_user()`, `put_user()`, `memdup_user()`, `memdup_sockptr()`, `compat_ptr()`, and compat handling for connectx3.
- IPv4/IPv6 support dependencies: AF-specific address validation/conversion, IPv4-mapped IPv6 rules, flowlabel and DSCP handling, IPv6 socket state cloning under `CONFIG_IPV6`.

## Risks And Edge Cases

- The chunk is rich in packed sockaddr parsing. Bindx/connectx/sendv address-list handling relies on correctly advancing by AF-specific sockaddr length and validating partial trailing entries.
- Multiple options mutate user-provided kernel copies in-place, such as rewriting assoc ids for TCP-style sockets or normalizing PR policy values; this is internal to the copied buffer but makes helper side effects important.
- `sctp_sendmsg()` may sleep in `sctp_wait_for_sndbuf()` and release the socket lock. The `SCTP_SENDALL` loop contains an explicit re-derive of the list cursor to handle associations being peeled off or freed while sleeping.
- `sctp_wait_for_sndbuf()` verifies `sk != asoc->base.sk` after sleeping, indicating migration/peeloff can invalidate cached socket ownership.
- ASCONF add/delete changes local bind-address source states before/around peer acknowledgement; rollback and pending-delete behavior depend on later ASCONF ACK processing outside this chunk.
- `sctp_send_asconf_add_ip()` calls `sctp_add_bind_addr()` in a loop but does not visibly break on intermediate errors inside that loop; report merger should check related code/history if investigating ASCONF robustness.
- `sctp_close()` decides ABORT versus SHUTDOWN based on unread data across socket and association ULP queues, plus zero linger; this can surprise users expecting graceful close when data remains unread.
- Port binding conflict logic depends on address-family comparison and device binding. Reuse/reuseport fast paths must stay aligned with TCP/UDP semantics and UID rules.
- `sctp_setsockopt()` caps copied option data with a large computed upper bound. Individual helpers still need precise `optlen` validation; array options such as stream reset use overflow-aware length checks.
- Some behavior is intentionally policy-limited: TCP-style sockets reject UDP-only options, peeled-off sockets cannot listen or be peeled again, interleaving requires both netns support and fragment interleave, and PF state may be hidden by `pf_expose`.
- `sctp_hash()` is a visible stub returning 0, so actual endpoint hashing for listening occurs through SCTP-specific endpoint hash helpers rather than the proto hash hook.

## Unresolved Cross-Chunk References

- `sctp_wait_for_connect()` begins at line 9372 and continues beyond the chunk. Its complete timeout, error, state-transition, and wait cleanup behavior must be read from the next chunk.
- Forward-declared `sctp_wait_for_accept()`, `sctp_wait_for_close()`, and `sctp_sock_migrate()` are called in this chunk but their implementations are beyond line 9374.
- The final `struct proto sctp_prot`, IPv6 proto setup, and their exact operation table wiring are outside this chunk.
- ASCONF completion, queued ASCONF transmission after ACK, and pending address deletion finalization are handled by other SCTP modules or later code not included here.
- Association/endpoint/transport constructors, destructors, reference rules, hash tables, and lookup implementations are external and required to fully validate lifetime safety.
- ULP event constructors/readers/freeing, stream scheduler implementation, PR-SCTP pruning, SCTP state-machine primitive semantics, and authentication key reference semantics are external dependencies.
- The code references many SCTP constants and structures from headers under `include/` and `net/sctp/`; exact ABI layout and option numbers are not defined in this chunk.


### chunk_3b5039430350_0002 lines 9375-9729

# Chunk Research: chunk_3b5039430350_0002

Source path: `sources/linux/net/sctp/socket.c`
Line range: 9375-9729

## Scope

This chunk covers the tail of connection wait handling, listen accept/close wait helpers, recursive receive-SKB owner migration, `sctp_sock_migrate()`, and the IPv4/IPv6 `struct proto` registrations for SCTP sockets.

## APIs And Entry Points

- `sctp_wait_for_connect(struct sctp_association *asoc, long *timeo_p)` is entered before this chunk and ends here at lines 9375-9432. In this visible portion it waits on `asoc->wait` until the association reaches `ESTABLISHED`, shutdown/error/dead state, signal interruption, or timeout/nonblocking return.
- `sctp_wait_for_accept(struct sock *sk, long timeo)` waits for a listening endpoint to have an association queued on `sctp_sk(sk)->ep->asocs`, returning `0`, `-EINVAL`, `-EAGAIN`, or a signal-derived error.
- `sctp_wait_for_close(struct sock *sk, long timeout)` waits until the endpoint association list becomes empty, a signal arrives, or the timeout expires.
- `sctp_skb_set_owner_r_frag(struct sk_buff *skb, struct sock *sk)` recursively applies SCTP receive ownership to an SKB and all fragment SKBs.
- `sctp_sock_migrate(struct sock *oldsk, struct sock *newsk, struct sctp_association *assoc, enum sctp_socket_type type)` moves one SCTP association and its queued traffic from an old socket to a new socket, as used by peeloff/accept paths referenced outside this chunk.
- `sctp_prot` registers the IPv4 SCTP `struct proto` operations with core networking.
- Under `CONFIG_IPV6`, `sctp_v6_destruct_sock()`, `sctp_v6_init_sock()`, and `sctpv6_prot` register the SCTPv6 protocol operations and IPv6-specific object layout.

## Control Flow

### Connect Wait Tail

The visible part of `sctp_wait_for_connect()` holds an association reference, prepares an exclusive wait on `asoc->wait`, and checks stop conditions in a fixed order: nonblocking/expired timeout, socket receive shutdown, socket or association error/death, pending signal, then established state. If still waiting, it releases the socket lock, sleeps with `schedule_timeout()`, reacquires the lock, and writes the remaining timeout back through `timeo_p`.

The shared `out` path always calls `finish_wait()` and drops the association reference. Error labels translate association startup failure into `-ETIMEDOUT` when `init_err_counter + 1 > max_init_attempts`, otherwise `-ECONNREFUSED`; signals use `sock_intr_errno(*timeo_p)`; zero timeout uses `-EINPROGRESS`.

### Accept And Close Waits

`sctp_wait_for_accept()` loops on `sk_sleep(sk)` while the endpoint association list is empty. It releases the socket lock around `schedule_timeout()` and validates after wakeup that the socket is still listening and not receive-shutdown. A newly available association returns success. Signals and timeout become `sock_intr_errno(timeo)` and `-EAGAIN`.

`sctp_wait_for_close()` is simpler: it sleeps on `sk_sleep(sk)` until the endpoint has no associations, a signal is pending, or `timeout` reaches zero. It does not return an error value, so callers must treat it as best-effort drain waiting.

### SKB Receive Ownership

`sctp_skb_set_owner_r_frag()` descends through `skb_walk_frags()` when `skb->data_len` is nonzero, then calls `sctp_skb_set_owner_r()` on the current SKB. The dependency in `include/net/sctp/sctp.h` orphans the SKB, assigns `skb->sk`, sets the SCTP receive destructor, and adds `event->rmem_len` to the new socket receive-memory accounting.

### Socket Migration

`sctp_sock_migrate()` first preserves the new socket endpoint pointer after an earlier structure copy performed by code outside this chunk. It inserts `newsk` into the same SCTP port bind bucket as `oldsk` under the bind hash bucket spinlock and copies `inet_num`.

It then duplicates the endpoint bind address list with `sctp_bind_addr_dup()`. If this allocation fails, migration returns immediately with the error. On success it initializes auto-ASCONF state for the new SCTP socket.

Receive queue migration scans `oldsk->sk_receive_queue`; SKBs whose `sctp_ulpevent->asoc` matches the migrated association are unlinked, appended to `newsk->sk_receive_queue`, and recursively re-owned for receive accounting.

Partial-delivery state is copied from `assoc->ulpq.pd_mode` into `newsk`'s socket-level `pd_mode`. If the old socket is in partial delivery mode, matching SKBs in `oldsp->pd_lobby` move either to `newsp->pd_lobby` when this association remains in partial delivery, or to `newsk->sk_receive_queue` otherwise. Matching SKBs are re-owned. If the migrated association is in partial delivery, `sctp_clear_pd(oldsk, NULL)` clears pending partial-delivery state on the old socket.

The helper then re-owns receive SKBs still stored in association ULP queues via `sctp_for_each_rx_skb(assoc, newsk, sctp_skb_set_owner_r_frag)`, sets `newsp->type`, locks `newsk` with `lock_sock_nested()`, clears write ownership on transmitted/outstanding chunks, calls `sctp_assoc_migrate()` to move the association to the new endpoint/socket, then restores write ownership to chunks whose SKBs now need the new socket owner.

Finally, it sets `newsk` state. A closed TCP-style association becomes `SCTP_SS_CLOSED` and sets `RCV_SHUTDOWN`; all other cases become `SCTP_SS_ESTABLISHED`. The new socket lock is released before returning success.

### Protocol Registration

`sctp_prot` maps core socket operations to SCTP implementations such as close, disconnect, accept, ioctl, init/destroy, shutdown, getsockopt/setsockopt including BPF bypass, sendmsg/recvmsg, bind/bind_add, backlog receive, hash/unhash, and memory-pressure accounting. It sets `.no_autobind = true`, object sizing for `struct sctp_sock`, user-copy bounds from `subscribe` through `initmsg`, SCTP sysctl memory vectors, memory allocation counters, and socket allocation counters.

When IPv6 is enabled, `sctp_v6_init_sock()` delegates to `sctp_init_sock()` and then replaces `sk_destruct` with `sctp_v6_destruct_sock()` so destruction uses `inet6_sock_destruct()`. `sctpv6_prot` mirrors the IPv4 operation table but uses `struct sctp6_sock`, an IPv6 private-info offset, and user-copy bounds through the embedded `sctp` member.

## State And Data Structures

- Association state: `asoc->state`, `asoc->base.dead`, `asoc->wait`, `asoc->init_err_counter`, `asoc->max_init_attempts`, `asoc->ulpq.pd_mode`, `asoc->ulpq.lobby`, `asoc->ulpq.reasm`, `asoc->ulpq.reasm_uo`, and association TX queues reached through earlier helpers.
- Socket state: `sk_shutdown`, `sk_err`, `sk_sleep(sk)`, `sk_receive_queue`, socket lock state, `sk_destruct`, protocol state via `inet_sk_set_state()`, `sk_wmem` ownership through chunk SKB owners, and `sk_rmem_alloc` receive accounting through `sctp_skb_set_owner_r()`.
- SCTP socket state: `sctp_sk(sk)->ep`, `bind_hash`, `pd_mode`, `pd_lobby`, `type`, auto-ASCONF list membership, and endpoint bind addresses.
- Global/protocol state: `sctp_port_hashtable`, SCTP memory-pressure globals, SCTP sysctl memory arrays, and exported protocol tables.

## Dependencies

- Wait and locking primitives: `DEFINE_WAIT`, `prepare_to_wait_exclusive()`, `prepare_to_wait()`, `finish_wait()`, `schedule_timeout()`, `release_sock()`, `lock_sock()`, `lock_sock_nested()`, `signal_pending()`, and `sock_intr_errno()`.
- SCTP association and socket helpers: `sctp_association_hold()`, `sctp_association_put()`, `sctp_state()`, `sctp_sstate()`, `sctp_style()`, `sctp_sk()`, `sctp_assoc_migrate()`, `sctp_auto_asconf_init()`, `sctp_clear_pd()`, `sctp_for_each_rx_skb()`, `sctp_for_each_tx_datachunk()`, `sctp_clear_owner_w()`, and `sctp_set_owner_w()`.
- Queue and SKB helpers: `sctp_skb_for_each()`, `sctp_skb2event()`, `__skb_unlink()`, `__skb_queue_tail()`, `skb_walk_frags()`, and `sctp_skb_set_owner_r()`.
- Bind and namespace helpers: `sctp_phashfn()`, `sock_net()`, `inet_sk()`, `sk_add_bind_node()`, and `sctp_bind_addr_dup()`.
- Core protocol table callbacks are defined elsewhere in this file or SCTP subsystem: `sctp_close`, `sctp_disconnect`, `sctp_accept`, `sctp_ioctl`, `sctp_init_sock`, `sctp_destroy_sock`, `sctp_shutdown`, `sctp_setsockopt`, `sctp_getsockopt`, `sctp_bpf_bypass_getsockopt`, `sctp_sendmsg`, `sctp_recvmsg`, `sctp_bind`, `sctp_bind_add`, `sctp_backlog_rcv`, `sctp_hash`, and `sctp_unhash`.

## Risks And Edge Cases

- `sctp_wait_for_connect()` starts inside this chunk, so caller lock/refcount expectations and the initial signature are cross-chunk context. The visible code assumes the caller owns the socket lock before sleeping and that holding `asoc` prevents destruction while the lock is dropped.
- `sctp_wait_for_accept()` sleeps before checking whether the socket is still listening if the association list is initially empty. This is normal kernel wait-loop style, but correctness depends on wakeups from accept-queue producers and shutdown paths outside this chunk.
- `sctp_wait_for_close()` ignores whether it returned because of timeout, signal, or an empty association list. Callers must not infer guaranteed closure solely from this helper returning.
- `sctp_sock_migrate()` mutates bind hash state before `sctp_bind_addr_dup()` can fail. If the bind-address duplication fails, this visible code returns without undoing bind-hash insertion; cleanup expectations are outside this chunk and should be verified in the caller/allocation failure path.
- Receive ownership migration changes memory accounting for nested SKB fragments. Any skipped queue or missed fragment would leave `skb->sk` or receive accounting attached to the old socket.
- Partial-delivery migration relies on matching `event->asoc == assoc` and on socket-level `pd_mode` counts being consistent with association-level `ulpq.pd_mode`. The call `sctp_clear_pd(oldsk, NULL)` uses a null association, so behavior depends on `sctp_clear_pd()`'s count-based path and whether other associations on `oldsk` are also in partial delivery.
- The TX ownership sequence clears old owners, migrates association endpoint/socket references, and then sets new owners. Errors are not handled after this point, so functions in that sequence are assumed non-failing.
- `lock_sock_nested(newsk, SINGLE_DEPTH_NESTING)` relies on the caller having just allocated `newsk`, preventing lock-order contention with other paths. If a future caller reused this helper for an exposed socket, the lock ordering assumption would need revalidation.
- The protocol tables expose user-copy regions via `useroffset` and `usersize`; any layout change to `struct sctp_sock` or `struct sctp6_sock` around `subscribe` and `initmsg` must keep these bounds correct.
- IPv6 protocol registration is conditionally compiled. Cross-build behavior depends on `CONFIG_IPV6` and on matching object-size/layout assumptions for `struct sctp6_sock`.

## Unresolved Cross-Chunk References

- The beginning of `sctp_wait_for_connect()` before line 9375 is outside this chunk, including its full signature, caller contract, and initial lock state.
- Callers of `sctp_wait_for_accept()`, `sctp_wait_for_close()`, and `sctp_sock_migrate()` are outside this line range; accept/peeloff error cleanup and state transitions need adjacent chunks for complete reasoning.
- Definitions for most protocol callbacks referenced by `sctp_prot` and `sctpv6_prot` are outside this chunk.
- The "above structure copy" mentioned in `sctp_sock_migrate()` is outside this chunk and is necessary to understand which fields from `oldsp` were copied into `newsp` before endpoint restoration.
- `sctp_assoc_migrate()` is defined outside this file range and performs the actual association endpoint/socket reference transfer; this chunk only shows the call ordering around it.
- Helper behavior for `sctp_bind_addr_dup()`, `sctp_clear_pd()`, `sctp_set_owner_w()`, `sctp_clear_owner_w()`, and `sctp_skb_set_owner_r()` is external to the requested line window, though local control flow depends on their memory-accounting and refcount side effects.


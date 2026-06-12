# Research: sources/linux/net/core/skmsg.c

## Purpose

`skmsg.c` implements socket message (`struct sk_msg`) scatter-gather management and psock (`struct sk_psock`) data paths used by BPF sockmap, stream parser, stream verdict, skb verdict, TLS receive verdict handling, and redirected socket ingress. It bridges socket buffers, scatterlists, BPF program verdicts, and userspace `recvmsg()` delivery.

The file has two main responsibilities: managing `sk_msg` buffers and memory accounting, and orchestrating `sk_psock` lifecycle, ingress queues, backlog retries, BPF verdict execution, and callback replacement on sockets.

## Important APIs and Data Structures

- `struct sk_msg` carries scatter-gather data in `msg->sg.data[]`, circular indices `start`, `end`, `curr`, aggregate `size`, `copybreak`, optional owning `skb`, optional originating `sk`, redirection socket state, and list linkage for psock ingress.
- `struct sk_psock` owns the socket-side BPF state: attached programs in `psock->progs`, ingress message list, ingress skb queue, workqueue state, stream parser state, callback backups, link list, reference count, redirect sockets, and TX/RX state flags.
- Scatterlist helpers such as `sk_msg_elem()`, `sk_msg_iter_next()`, `sk_msg_iter_var_next()`, `sk_msg_iter_var_prev()`, `sk_msg_full()`, and `sk_msg_check_to_free()` are used to treat the sg array as a bounded circular buffer.
- Exported message APIs include `sk_msg_alloc()`, `sk_msg_clone()`, `sk_msg_return_zero()`, `sk_msg_return()`, `sk_msg_free_nocharge()`, `sk_msg_free()`, `sk_msg_free_partial()`, `sk_msg_trim()`, `sk_msg_zerocopy_from_iter()`, `sk_msg_memcopy_from_iter()`, `sk_msg_recvmsg()`, and `sk_msg_is_readable()`.
- Exported psock APIs include `sk_psock_init()`, `sk_psock_drop()`, `sk_psock_msg_verdict()`, and `sk_psock_tls_strp_read()`. Non-exported start/stop helpers install stream parser or verdict callbacks.
- BPF verdict values are normalized by `sk_psock_map_verd()` into internal `__SK_PASS`, `__SK_DROP`, and `__SK_REDIRECT` outcomes.

## Control Flow

`sk_msg_alloc()` grows a message to a requested size using the socket page-frag cache. It refills page fragments, checks write memory scheduling with `sk_wmem_schedule()`, coalesces adjacent sg entries when possible, charges socket memory, advances circular sg indices, and trims back to the original size on allocation failure.

`sk_msg_clone()` copies a byte range from one `sk_msg` to another by walking the source sg elements from an offset, coalescing adjacent destination entries on the same page when possible, otherwise adding new page-backed entries and charging memory. Freeing and trimming paths reverse these operations with precise socket memory uncharging and page release, while preserving `copybreak`/`curr` invariants after tail trims.

Input iterator helpers split into zero-copy and memcpy paths. `sk_msg_zerocopy_from_iter()` pins user pages with `iov_iter_get_pages2()`, converts them into sg entries, charges memory, and reverts the iterator on failure. `sk_msg_memcopy_from_iter()` copies into already allocated sg storage from `msg->sg.curr` and `copybreak`, using nocache copy when route capabilities request it.

Receive flow begins with `sk_msg_recvmsg()` calling `__sk_msg_recvmsg()`. It peeks the first psock ingress message, copies page-backed sg data to the userspace iterator, optionally honors `MSG_PEEK`, updates offsets and lengths for consumed data, uncharges memory for non-skb-backed messages, maintains psock total message length, drops page refs for consumed elements, and dequeues/frees fully consumed `sk_msg` objects.

Psock ingress of skbs is built around `sk_psock_skb_ingress_enqueue()`. It maps skb bytes into a scatterlist with `skb_to_sgvec()`, linearizes and retries when the skb has too many fragments, records the skb in a new `sk_msg`, queues the message to `psock->ingress_msg`, and wakes socket data-ready handling. `sk_psock_skb_ingress()` handles redirected skbs from other sockets with receive memory accounting and owner transfer; `sk_psock_skb_ingress_self()` handles data already owned by the same socket.

The backlog worker `sk_psock_backlog()` drains `psock->ingress_skb`. It restores partial progress from `work_state`, clears skb redirect metadata, either sends data to the socket or enqueues it as ingress depending on the skb ingress flag, stores state and reschedules on `-EAGAIN`, reports hard errors, and frees fully processed skbs.

Lifecycle starts in `sk_psock_init()`, which rejects incompatible sockets, saves protocol/callback pointers, initializes locks, queues, work, links, and state, installs `sk_user_data`, and holds the socket. `sk_psock_drop()` restores protocol state, stops parser/verdict hooks, disables TX, and schedules RCU work. `sk_psock_destroy()` finishes stream parser teardown, cancels backlog work, purges ingress messages/skbs, drops BPF programs and links, releases redirect socket refs, releases the owning socket, and frees the psock.

BPF verdict flow runs attached programs under RCU. `sk_psock_msg_verdict()` executes a message parser/verdict program and stores apply-byte and redirect state. `sk_psock_verdict_recv()` executes stream or skb verdict programs on received skbs, then `sk_psock_verdict_apply()` passes data to local ingress, redirects it to another psock workqueue, or drops/eats the skb. TLS receive uses `sk_psock_tls_strp_read()` and `sk_psock_tls_verdict_apply()` for a narrower redirect/pass/drop path.

When `CONFIG_BPF_STREAM_PARSER` is enabled, `sk_psock_init_strp()` creates a `strparser`, `sk_psock_start_strp()` replaces `sk_data_ready` and `sk_write_space`, and parser callbacks run stream parser and stream verdict programs. Without parser mode, verdict mode replaces `sk_data_ready` with `sk_psock_verdict_data_ready()`, which invokes socket `read_skb()` and then wakes psock readers.

## Dependencies

- Core headers: `linux/skmsg.h`, `linux/skbuff.h`, `linux/scatterlist.h`, `net/sock.h`, `net/tcp.h`, `net/tls.h`, and sock tracepoints.
- Socket memory accounting: `sk_page_frag()`, `sk_page_frag_refill()`, `sk_wmem_schedule()`, `sk_mem_charge()`, `sk_mem_uncharge()`, `sk_rmem_schedule()`, `skb_set_owner_r()`, `atomic_read/sub` on receive memory, and socket buffer limits.
- skb utilities from `skbuff.c`: `skb_to_sgvec()`, `skb_linearize()`, `skb_send_sock()`, `skb_get()`, `kfree_skb()`, `sock_drop()`, `tcp_eat_skb()`, and skb BPF redirect flags.
- BPF sockmap infrastructure: `sk_psock()` lookup, program pointers in `psock->progs`, `bpf_prog_run_pin_on_cpu()`, psock state flags, psock links, cork handling, redirect metadata, and map/program reference helpers.
- TCP/TLS/parser integration: `tcp_bpf_strp_read_sock`, `tcp_sk(sk)->copied_seq`, `tls_sw_has_ctx_rx()`, `strp_init()`, `strp_data_ready()`, `strp_stop()`, and `strp_done()`.
- Concurrency primitives: RCU read sections, socket callback lock, spin locks with bottom halves disabled, delayed work, mutexes, RCU work, refcount get/put, and callback replacement via `WRITE_ONCE()`.

## Integration Points

- BPF sockmap and skmsg programs use this file to allocate message buffers, run verdict programs, apply redirects, and surface data through psock ingress queues.
- TCP and TLS receive paths integrate through stream parser callbacks, verdict callbacks, `read_skb()`, `tcp_eat_skb()`, and TLS software receive context detection.
- Userspace receive integrates through `recvmsg()` copying from `psock->ingress_msg`, with `MSG_PEEK` preserving queued data.
- Socket callback replacement integrates with `sk_data_ready` and `sk_write_space`, while preserving saved callbacks so protocol behavior can be restored on drop.
- Cross-socket redirects integrate by fetching the redirect socket from skb or sk_msg metadata, locating the target psock, queueing onto its `ingress_skb`, and scheduling its backlog work.

## Risks

- Scatterlist circular-index handling is delicate; off-by-one errors in `start`, `end`, `curr`, or `copybreak` can leak pages, skip bytes, or corrupt later copies.
- Memory accounting differs for skb-backed versus page-backed messages. Mixing `sk_mem_charge()`, `sk_rmem_schedule()`, `sk_wmem_schedule()`, `atomic_sub()`, and owner transfer incorrectly can overrun socket limits or leak accounting.
- Redirect paths run under RCU and interact with socket teardown. Missing psock state checks, socket refs, or callback restoration can race with close and map updates.
- Backlog retry state must preserve offset/length and redirect metadata on `-EAGAIN`; otherwise data can be duplicated, dropped, or delivered out of order.
- `skb_to_sgvec()` can fail on highly fragmented skbs, and the linearize fallback can fail under memory pressure. Callers treat this as retryable in some paths, so changing error codes affects data loss versus retry behavior.
- Callback replacement for stream parser/verdict mode is invasive. Incorrect start/stop sequencing can leave stale callbacks or bypass TLS handling.

## Test and Build Signals

- Build coverage should include configurations with and without `CONFIG_BPF_STREAM_PARSER`, with TLS enabled, and with BPF sockmap/skmsg support enabled.
- Functional signals include sockmap selftests for stream parser, stream verdict, skb verdict, sk_msg redirect, local ingress delivery, cross-socket redirect, and `MSG_PEEK` behavior.
- Stress tests should exercise memory pressure, fragmented skbs exceeding `MAX_MSG_FRAGS`, linearize retry, short user copies, partial backlog sends, `-EAGAIN` rescheduling, and rapid map remove/add while sockets close.
- Runtime instrumentation should watch psock ingress queue lengths, `psock->msg_tot_len`, socket memory counters, BPF verdict outcomes, workqueue reschedules, and warnings from parser or skb scatterlist conversion paths.

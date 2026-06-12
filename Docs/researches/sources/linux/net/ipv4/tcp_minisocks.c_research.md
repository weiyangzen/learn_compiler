# Research: sources/linux/net/ipv4/tcp_minisocks.c

## Purpose

`tcp_minisocks.c` implements the compact TCP socket states used before and after full established sockets: request sockets for `SYN_RECV`, child socket creation from open requests, and TIME-WAIT sockets. It contains protocol checks for packets hitting TIME-WAIT and SYN-RECV state, creation of accepted child sockets, transition of full sockets into TIME-WAIT, and request/child processing helpers shared by IPv4 and IPv6.

## Important APIs and Data Structures

- `tcp_timewait_state_process()` validates and classifies packets arriving for TIME-WAIT or FIN-WAIT-2 mini sockets and returns `enum tcp_tw_status` actions.
- `tcp_time_wait()` converts a full TCP socket into an `inet_timewait_sock` / `tcp_timewait_sock`, schedules its lifetime, updates metrics, and closes the full socket.
- `tcp_twsk_destructor()` and `tcp_twsk_purge()` clean up MD5/AO/PSP state and purge TIME-WAIT sockets during namespace teardown.
- `tcp_openreq_init_rwin()` computes initial receive window and window scaling for a request socket.
- `tcp_ca_openreq_child()` chooses and initializes congestion control for a child socket, honoring destination metrics when possible.
- `tcp_create_openreq_child()` clones a listener/request into a full child socket and initializes generic TCP state derived from the handshake.
- `tcp_check_req()` processes packets for a request socket and either retransmits SYN-ACK, drops, resets, returns a Fast Open child, or creates/completes a full child socket.
- `tcp_child_process()` feeds a packet to a child socket after lookup or creation.

## Control Flow

TIME-WAIT receive processing starts in `tcp_timewait_state_process()`. It parses timestamp options when available, applies PSP policy, and performs PAWS checks. For `TCP_FIN_WAIT2` mini sockets it rejects policy failures, out-of-window segments, RSTs, unexpected SYNs, duplicate ACKs, and invalid data; a valid final FIN moves the mini socket into true `TCP_TIME_WAIT`, updates receive-next and timestamp state, reschedules the timer, and requests an ACK.

For true TIME-WAIT, in-window bare ACK/RST segments either refresh the timer, update timestamp state, kill the bucket if RFC1337 protection permits, or are ignored. A new acceptable SYN can return `TCP_TW_SYN` with a safe new initial sequence number, allowing the IPv4/IPv6 receive path to try a listener. Other out-of-window non-RST segments can request a rate-limited ACK, while PAWS failures update PAWS statistics and drop reasons.

`tcp_time_wait()` allocates a TIME-WAIT socket from the namespace death row, copies address-family-independent TCP state such as marks, priorities, receive scaling, timestamps, send/receive sequence numbers, receive window, tx delay, tx hash, queue mappings, and optional IPv6 fields. It copies MD5/AO state through `tcp_time_wait_init()` and `tcp_ao_time_wait()`, chooses a timeout at least as long as the adjusted RTO and fixed to `TCP_TIMEWAIT_LEN` for true TIME-WAIT, then performs the hash dance and schedules expiration. If allocation fails it increments overflow stats. It always updates metrics and completes the original socket with `tcp_done()`.

Request setup uses `tcp_openreq_init_rwin()` to derive MSS, clamp, full receive space, optional BPF-provided initial receive window, destination initial receive window, and negotiated window scale. `tcp_ca_openreq_child()` tries destination-metric congestion-control selection first, falls back to a listener-selected or default algorithm, and sets the child congestion state to open.

`tcp_create_openreq_child()` clones the listener through `inet_csk_clone_lock()`, then initializes receive and send sequence state, timers, timestamp and SACK options, window fields, retransmission accounting for SYN-ACK timeouts, timestamp offset, AO/MD5 placeholders, ECN mode, Fast Open pointers, BPF congestion-control clone state, passive-open stats, and user-frag xarray state. It returns the locked child socket for address-family-specific completion.

`tcp_check_req()` is the main SYN-RECV packet validator. It parses options and timestamps, rejects invalid echoed timestamp ranges, applies PAWS, handles pure retransmitted SYNs by rate-limited SYN-ACK retransmission, rejects invalid ACKs, performs sequence-window checks, handles RST/SYN reset cases, requires ACK for normal completion, records Accurate ECN option state, returns the Fast Open child when applicable, honors `TCP_DEFER_ACCEPT` by dropping bare ACKs, and otherwise calls the listener's `syn_recv_sock()` operation to create a child. It then updates timestamps, drops or steals the request as needed, saves RX hash, measures SYN-ACK RTT, and completes the hash dance. Overflow and embryonic reset paths update stats, optionally send reset, and unlink or preserve request ownership depending on races.

`tcp_child_process()` records NAPI/RX metadata, counts incoming segments, directly runs `tcp_rcv_state_process()` if the child is not owned by user context, wakes the parent when the child leaves `TCP_SYN_RECV`, or queues the skb to child backlog.

## Dependencies

This file depends on generic TCP state processing, inet request sockets, inet timewait sockets, route/destination metrics, congestion-control registry, TCP ECN and Accurate ECN helpers, TCP-AO and TCP-MD5 optional support, Fast Open request handling, sync with namespace death rows, PSP policy hooks, BPF receive-window and congestion-control hooks, SMC negotiation state, and statistics/drop-reason infrastructure.

## Integration Points

- Called from `tcp_ipv4.c` and IPv6 receive paths for TIME-WAIT classification, request validation, child creation, and child packet processing.
- `tcp_time_wait()` is used by TCP close paths and calls `tcp_update_metrics()` from `tcp_metrics.c`.
- Child congestion control is connected to destination route metrics through `RTAX_CC_ALGO`.
- Request sockets use address-family callbacks, so IPv4 supplies `tcp_v4_reqsk_send_ack()` and `tcp_v4_syn_recv_sock()` while IPv6 supplies equivalents.
- ECN, Fast Open, MD5, AO, SMC, and PSP state negotiated during SYN processing is transferred into the accepted child here.

## Risks

- TIME-WAIT handling balances RFC behavior, PAWS, RST assassination protection, and port reuse. Small sequence/timestamp mistakes can allow old duplicate data, unnecessary resets, or failed reconnects.
- `tcp_check_req()` has many race-sensitive ownership paths: requests can be stolen, dropped, migrated, or completed by another CPU. Incorrect `req_stolen` or unlink handling can leak requests or drop valid handshake packets.
- Child creation copies large amounts of listener/request state. Missing a field can produce subtle post-accept behavior changes in ECN, timestamps, Fast Open, retransmission accounting, or receive windows.
- Window and timestamp validation must remain strict enough to resist spoofed packets but permissive enough for legitimate retransmissions and Fast Open cases.
- Optional feature blocks for AO, MD5, SMC, IPv6, and page/user-frag behavior change object lifetime and header sizing.

## Test and Build Signals

- Compile coverage should include combinations of `CONFIG_TCP_MD5SIG`, `CONFIG_TCP_AO`, `CONFIG_IPV6`, `CONFIG_SMC`, and syncookie/Fast Open support.
- Runtime tests should cover normal three-way handshake, SYN-ACK retransmission, `TCP_DEFER_ACCEPT`, listen overflow with and without `tcp_abort_on_overflow`, Fast Open accept, syncookie child creation, TIME-WAIT ACK/RST/new-SYN behavior, FIN-WAIT-2 mini-socket transition, and namespace teardown purging.
- Useful counters include `TCP_MIB_PASSIVEOPENS`, `LINUX_MIB_TCPDEFERACCEPTDROP`, `LINUX_MIB_LISTENOVERFLOWS`, `LINUX_MIB_EMBRYONICRSTS`, `LINUX_MIB_TCPTIMEWAITOVERFLOW`, `LINUX_MIB_PAWS_TW_REJECTED`, and SYN-RECV ACK-skip metrics.

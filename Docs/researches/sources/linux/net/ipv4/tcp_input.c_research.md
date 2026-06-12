# Research: sources/linux/net/ipv4/tcp_input.c

## Purpose

`tcp_input.c` implements the Linux TCP receive-side core for IPv4/IPv6-independent TCP sockets. It validates incoming segments, parses TCP options, processes ACK/SACK/ECN feedback, manages receive and out-of-order queues, updates RTT/RTO and delivery-rate samples, drives congestion-control state transitions, handles reset/FIN/urgent data, completes active and passive connection setup, and creates listener-side SYN requests.

Although the file lives under `net/ipv4`, most logic is protocol-family neutral and is called by both IPv4 and IPv6 TCP receive paths through address-family callbacks. Its central role is to translate incoming `sk_buff` TCP segments into socket state changes: advancing `snd_una` and `rcv_nxt`, queueing payload for userspace, generating ACK decisions, maintaining retransmission/loss accounting, and moving sockets through the TCP state machine.

## Important APIs/Data Structures

- Exported or externally used receive-path entry points:
  - `tcp_rcv_established()` handles the hot established-state receive path, with a fast header-prediction path and a complete slow path.
  - `tcp_rcv_state_process()` handles all non-`ESTABLISHED`/`TIME_WAIT` states, including `LISTEN`, `SYN_SENT`, `SYN_RECV`, closing states, and state transitions after ACK/FIN processing.
  - `tcp_conn_request()` builds request sockets for listener SYNs, including syncookie, TFO, ECN, AO, SMC, MSS, timestamp, and route setup.
  - `tcp_get_syncookie_mss()` returns the MSS used when a SYN cookie should be generated.
  - `tcp_finish_connect()` and `tcp_init_transfer()` complete active/passive establishment and initialize congestion control, metrics, buffers, path MTU probing, and BPF sock-ops callbacks.
  - `tcp_parse_options()` and `tcp_parse_mss_option()` parse TCP options and are exported/reused outside this file.
  - `tcp_reset()`, `tcp_fin()`, `tcp_done_with_error()`, `tcp_simple_retransmit()`, `tcp_enter_loss()`, `tcp_enter_recovery()`, `tcp_enter_cwr()`, `tcp_cwnd_reduction()`, `tcp_clear_retrans()`, `tcp_rcv_space_adjust()`, `tcp_initialize_rcv_mss()`, `tcp_update_pacing_rate()`, `tcp_set_rto()`, `tcp_rearm_rto()`, `tcp_send_rcvq()`, `tcp_data_ready()`, and `__tcp_check_space()` provide shared TCP state, recovery, buffer, and notification behavior.
- Core per-socket structures are `struct sock`, `struct tcp_sock`, and `struct inet_connection_sock`. This file updates many `tcp_sock` fields, including `snd_una`, `snd_nxt`, `rcv_nxt`, `rcv_wup`, `snd_wnd`, `window_clamp`, `rcv_ssthresh`, `packets_out`, `sacked_out`, `lost_out`, `retrans_out`, `delivered`, `delivered_ce`, `srtt_us`, `mdev_us`, `rttvar_us`, `rx_opt`, `rack`, `rcvq_space`, and out-of-order/retransmission queues.
- `struct sk_buff` and `TCP_SKB_CB(skb)` carry per-packet TCP metadata: sequence ranges, ACK sequence, flags, SACK option offset, retransmission tags, transmit timing, delivered counters, GSO segmentation, and drop reasons.
- `struct tcp_sacktag_state` is the local state accumulator used while processing SACK blocks. It tracks SACK timestamps, reordering evidence, delivered packet/byte counts, flags, current MSS, and the `struct rate_sample` being filled.
- `struct rate_sample` is populated from ACK/SACK processing for congestion controls that consume delivery-rate, loss, ECN, delayed-ACK, and RTT information.
- Major flag sets include ACK-processing `FLAG_*` bits, retransmission commands `REXMIT_NONE`, `REXMIT_LOST`, `REXMIT_NEW`, TCP control bits such as `TCP_REMNANT`, and SACK/retransmission tags such as `TCPCB_SACKED_ACKED`, `TCPCB_LOST`, and `TCPCB_SACKED_RETRANS`.
- Request-side structures include `struct request_sock`, `struct inet_request_sock`, `struct tcp_request_sock`, `struct tcp_fastopen_cookie`, `struct tcp_options_received`, and address-family request ops.

## Control Flow

Established receive starts in `tcp_rcv_established()`. It refreshes TCP timestamps, tries a fast path when TCP flags, sequence number, ACK number, header length, and predicted window match `tp->pred_flags`, and handles two hot cases: pure ACKs from a bulk sender and in-sequence payload from a bulk receiver. The fast path may parse aligned timestamps, update `ts_recent`, process ACKs with `tcp_ack()`, queue data with `tcp_queue_rcv()`, run receive events, and send or defer ACKs. Any checksum failure, unexpected flag/option/window state, PAWS issue, out-of-window sequence, or complex data/ACK combination falls to the slow path.

The slow established path calls `tcp_validate_incoming()` for option parsing, PAWS, sequence validation, RST/SYN challenge handling, and BPF header parsing. It then runs `tcp_ack()` with slow-path timestamp-update flags, measures receive RTT from timestamps, processes urgent data with `tcp_urg()`, queues payload through `tcp_data_queue()`, pushes pending output, and checks whether an ACK should be sent.

ACK processing is centralized in `tcp_ack()`. It rejects too-old ACKs and ACKs for unsent data with RFC 5961 challenge ACK behavior, updates `snd_una` and send window state, parses SACK information through `tcp_sacktag_write_queue()`, handles ECN/CWR/AccECN feedback, removes fully acknowledged frames from the retransmission queue via `tcp_clean_rtx_queue()`, updates RACK reordering windows, processes TLP acknowledgments, runs `tcp_fastretrans_alert()` for dubious ACK/loss/ECN state transitions, resets TLP/RTO timers, produces delivery counters with `tcp_newly_delivered()`/`tcp_rate_gen()`, calls congestion control through `tcp_cong_control()`, and finally retransmits or sends new recovery data with `tcp_xmit_recovery()`.

SACK and loss recovery are split into detailed helpers. `tcp_sacktag_write_queue()` validates D-SACK/SACK blocks, sorts them, uses a receive SACK cache and retransmission-queue tree walks to tag newly SACKed ranges, may fragment or shift GSO skbs, updates packet counters, detects reordering, and records delivery-rate timing. Reno fallback emulates SACK accounting with duplicate ACK counters. RACK/NewReno/PRR recovery is driven by `tcp_identify_packet_loss()`, `tcp_fastretrans_alert()`, `tcp_enter_recovery()`, `tcp_enter_loss()`, `tcp_process_loss()`, `tcp_cwnd_reduction()`, and undo paths such as `tcp_try_undo_recovery()`, `tcp_try_undo_dsack()`, and `tcp_try_undo_loss()`.

Receive data queueing is handled by `tcp_data_queue()`. In-sequence data is memory-accounted with `tcp_try_rmem_schedule()`, appended or coalesced into `sk_receive_queue`, advances `rcv_nxt`, triggers receive-side RTT/MSS/window updates, processes FIN, drains any newly contiguous out-of-order data with `tcp_ofo_queue()`, removes consumed SACK blocks, and notifies userspace through `tcp_data_ready()`. Old, duplicate, zero-window, or over-window data is dropped with DSACK/quickack behavior. Out-of-order data goes to `tcp_data_queue_ofo()`, which inserts into `tp->out_of_order_queue` as an rbtree, merges overlaps, builds receive SACK blocks, coalesces adjacent skbs, and prunes on memory pressure.

Receive-buffer and advertised-window autotuning are updated by `tcp_measure_rcv_mss()`, `tcp_event_data_recv()`, `tcp_grow_window()`, `tcp_rcv_rtt_measure()`, `tcp_rcvbuf_grow()`, `tcp_rcv_space_adjust()`, `tcp_clamp_window()`, and queue-collapse/prune helpers. These paths adjust delayed-ACK behavior, receive MSS guesses, `rcv_ssthresh`, `window_clamp`, `sk_rcvbuf`, and out-of-order/receive queue memory layout.

Connection setup and non-established state flow are handled by `tcp_rcv_state_process()`. In `LISTEN`, SYNs are passed to `conn_request`. In `SYN_SENT`, `tcp_rcv_synsent_state_process()` parses SYN-ACK options, validates ACK/RST/SYN combinations, handles Fast Open cookies/data, initializes windows, and completes the active open through `tcp_finish_connect()`. In `SYN_RECV`, a valid ACK initializes transfer state, establishes AO, changes to `TCP_ESTABLISHED`, wakes sockets, updates window state, and enables fast path. Closing states process ACK, FIN, data-after-close, TIME_WAIT, abort-on-data, and final `tcp_done()` transitions.

Listener request creation starts in `tcp_conn_request()`. It enforces SYN backlog and accept-queue limits, chooses syncookie behavior, allocates and initializes a request sock, parses options, routes the request, initializes sequence/timestamp offsets, records ECN/AccECN/AO/SMC/TFO attributes, optionally saves the SYN header, tries TCP Fast Open child creation, sends SYN-ACK or cookie SYN-ACK through address-family ops, and accounts drops through `tcp_listendrop()`.

## Dependencies

- Header dependencies include core kernel memory/slab/module/sysctl/kernel/prefetch/bitops support, network destination and TCP internals, TCP ECN helpers, protocol memory helpers, INET common code, IPsec, unaligned access, error queue support, TCP tracepoints, jump-label rate limiting, busy-poll, and MPTCP.
- The file depends heavily on helpers and definitions from the TCP core: retransmission queue rbtree helpers, skb control block macros, sequence comparison helpers (`before()`, `after()`, `between()`), congestion-control callbacks, timers, ACK scheduling, ECN/AccECN helpers, RACK/TLP helpers, MPTCP hooks, Fast Open cache/child creation, TCP AO and MD5 validation context, syncookie generation, route/request operations, and socket memory accounting.
- Runtime knobs are read from `sock_net(sk)->ipv4` sysctls, including SACK/DSACK, ECN, syncookies, challenge ACK limit, invalid ACK rate limit, receive/send memory ranges, receive-buffer moderation, low-RTT receive-buffer threshold, pacing ratios, min RTT window, RACK recovery mode, Fast Retransmit/Reordering, compressed SACK ACK settings, timestamp/window-scaling enablement, and F-RTO.
- Conditional integrations include `CONFIG_TLS_DEVICE` clean-acked-data callbacks, `CONFIG_CGROUP_BPF` sock-ops parse/established callbacks, `CONFIG_IPV6` flow-label and IPv6 logging behavior, `CONFIG_SMC`, `CONFIG_TCP_AO`, `CONFIG_TCP_MD5SIG`, `CONFIG_SYN_COOKIES`, and `CONFIG_MPTCP`.

## Integration Points

- IPv4 and IPv6 receive functions call into `tcp_rcv_established()`, `tcp_rcv_state_process()`, and `tcp_conn_request()` after lower-layer packet validation and family-specific routing/hash work.
- Address-family callbacks in `icsk->icsk_af_ops` and TCP request ops provide `sk_rx_dst_set`, `rebuild_header`, `conn_request`, `route_req`, `send_synack`, sequence/timestamp initialization, and MSS clamp behavior.
- Congestion-control integration occurs through `icsk->icsk_ca_ops`: `ssthresh`, `cong_avoid`, optional `cong_control`, `pkts_acked`, `undo_cwnd`, and `sndbuf_expand`. The file supplies the standard ACK/loss/rate samples that these algorithms consume.
- Timer integration uses `tcp_reset_xmit_timer()`, `inet_csk_clear_xmit_timer()`, RTO/TLP/loss-probe scheduling, compressed ACK hrtimers, keepalive timers, and TIME_WAIT transitions.
- Userspace notification is via socket callbacks and flags: `sk_data_ready`, `sk_write_space`, `sk_state_change`, async wakeups, `SOCK_DONE`, `SOCK_DEAD`, `SOCK_NOSPACE`, `sk_err`, `sk_err_soft`, receive shutdown, and urgent-data signaling.
- Observability and accounting use tracepoints (`trace_tcp_probe`, `trace_tcp_rcv_space_adjust`, `trace_tcp_cwnd_reduction_tp`, reset/bad-checksum traces), `NET_INC_STATS`/`TCP_INC_STATS` MIB counters, `skb_drop_reason` values, warning/debug macros, and BPF hooks (`tcp_bpf_rtt`, sock-ops callbacks, BPF congestion-control ECN requests).
- Security/protocol-hardening integration includes PAWS checks, RFC 5961 challenge ACK throttling, syncookies, TCP AO/MD5 option handling, SMC option handling, security hook `security_inet_conn_established()`, reset validation, and out-of-window ACK rate limiting.

## Risks

- ACK processing is state-dense: small changes to `FLAG_*` propagation, `snd_una` updates, or `FLAG_SET_XMIT_TIMER` behavior can produce incorrect retransmission timers, missed recovery, or excess challenge ACKs.
- SACK/RACK accounting depends on consistent `sacked_out`, `lost_out`, `retrans_out`, `packets_out`, skb tag bits, highest-SACK hints, and retransmit hints. Counter drift can break packet-in-flight estimates and congestion response.
- Receive memory pressure paths intentionally collapse or prune queues and may reset SACK state. Bugs here risk data loss, duplicate delivery, receive-window stalls, or excessive retransmission.
- PAWS and sequence-window validation include compatibility exceptions for pure ACKs, FIN/RST edge cases, timestamp replay windows, and SYN challenges. Tightening or loosening these checks can regress interoperability or weaken blind-injection protections.
- Fast path correctness depends on `tp->pred_flags`, TCP header length, timestamp options, `rcv_nxt`, and send-window assumptions. Any missed invalidation can bypass slow-path checks; any overly broad invalidation can harm performance.
- AccECN/ECN logic spans data receive, ACK processing, SYN negotiation, option parsing, and challenge ACK reflection. Incorrect counter wrap or option-failure handling can misreport congestion or disable AccECN prematurely.
- TFO, MPTCP, SMC, AO, MD5, BPF, TLS-device, IPv6 flow-label, and syncookie conditionals create many build-configuration-specific paths. A change tested in a minimal config may miss failures in feature-rich configs.
- The listener path mixes resource limits, route lookup, request lifetime, syncookie/no-cookie behavior, and Fast Open child sockets. Error-path ownership of `req`, `dst`, `skb`, and child sockets must remain exact.

## Test/Build Signals

- Kernel build coverage should include `net/ipv4/tcp_input.c` under representative configs: baseline TCP, IPv6, MPTCP, SYN cookies, TCP AO/MD5, SMC, cgroup BPF sock-ops, TLS device, and ECN/AccECN-enabled builds.
- Runtime protocol signals include TCP MIB counters for checksum errors, PAWS rejects, challenge ACKs, SACK/DSACK receive/send, SACK reneging, reordering, Reno/SACK recovery, loss undo, spurious RTOs, TLP/MTU probe success/failure, receive queue drops, out-of-order queue drops/merges/prunes, ACK compression, Fast Open active/passive success/failure, listen overflows, and syncookie events.
- Tracepoints can validate behavior around receive entry, reset handling, bad checksums, receive-buffer growth, cwnd reduction, and TCP AO sequence-number-extension updates.
- Packet-level tests should cover fast-path pure ACK and in-sequence data, slow-path option parsing, PAWS failures, out-of-window ACK/data challenge behavior, RST validation, SYN-in-established challenges, FIN state transitions, urgent data, zero-window probes, DSACK generation, out-of-order queue insertion/merge/collapse, SACK reneging, Reno duplicate ACK recovery, RACK loss detection, TLP ACKs, F-RTO undo, MTU probe retransmit, and receive-buffer autotuning.
- Listener/setup tests should cover normal SYN/SYN-ACK/ACK, syncookie generation and validation paths, backlog overflow/drop accounting, TCP Fast Open with and without cookie/data acknowledgement, active-open SYN-ACK option handling, ECN/AccECN negotiation, timestamp/window-scale/SACK/MSS parsing, and request cleanup on route or allocation failure.
- Static/build-time warning signs include `WARN_ON_ONCE()` in skb segmentation/SACK/collapse paths, counter sanity checks under `FASTRETRANS_DEBUG`, object ownership issues in request error paths, and missing exported-symbol dependencies for `tcp_parse_options()` and `tcp_enter_cwr()`.

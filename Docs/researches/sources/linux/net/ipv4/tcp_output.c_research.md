# Research: sources/linux/net/ipv4/tcp_output.c

## Purpose

`tcp_output.c` is the core TCP transmit engine. It builds outbound TCP headers and options, chooses send windows and MSS values, segments and fragments queued data, drives normal transmission from the write queue, manages retransmission and tail loss probes, emits control packets such as SYN, SYN-ACK, ACK, FIN, RST, keepalive/window probes, and integrates TCP Small Queues and pacing.

## Important APIs/Data Structures

- `struct tcp_out_options` is the staging structure for outbound TCP options: MSS, timestamps, window scale, SACK blocks, Fast Open cookies, MPTCP, SMC, TCP-AO/MD5, AccECN, and BPF-written option space.
- `struct tsq_work` and per-CPU `tsq_work` implement deferred TCP Small Queues write work.
- Exported or externally used helpers include `tcp_mstamp_refresh()`, `tcp_rbtree_insert()`, `tcp_cwnd_restart()`, `tcp_select_initial_window()`, `tcp_fragment()`, `tcp_trim_head()`, `tcp_mss_to_mtu()`, `tcp_mtup_init()`, `tcp_sync_mss()`, `tcp_current_mss()`, `tcp_release_cb()`, `tcp_wfree()`, `tcp_pace_kick()`, `__tcp_retransmit_skb()`, `tcp_retransmit_skb()`, `tcp_xmit_retransmit_queue()`, `tcp_send_fin()`, `tcp_send_active_reset()`, `tcp_send_synack()`, `tcp_make_synack()`, `tcp_connect()`, `tcp_send_delayed_ack()`, `__tcp_send_ack()`, `tcp_send_ack()`, `tcp_write_wakeup()`, `tcp_send_probe0()`, and `tcp_rtx_synack()`.
- The main internal engines are `__tcp_transmit_skb()`, `tcp_write_xmit()`, `tcp_mtu_probe()`, option calculators (`tcp_syn_options()`, `tcp_synack_options()`, `tcp_established_options()`), and option serializer `tcp_options_write()`.

## Control Flow

Application data is placed on `sk_write_queue` by higher-level send paths and becomes eligible for `tcp_write_xmit()`. That function refreshes timestamps, optionally sends an MTU probe, checks pacing, congestion-window quota, receiver window, Nagle/TSO defer rules, TSQ limits, and fragments or grows SKBs as needed. Successfully transmitted SKBs are moved into the retransmit rb-tree by `tcp_event_new_data_sent()`, which advances `snd_nxt`, updates packet accounting, and rearms RTO handling.

`__tcp_transmit_skb()` is the final packet builder. It clones or copies an SKB if requested, computes options for SYN or established packets, pushes the TCP header, fills sequence/ACK/window/flags/urgent fields, writes options, computes TCP-MD5 or TCP-AO authentication if configured, lets BPF write custom header options, computes IPv4/IPv6 checksums, updates ACK/data statistics, sets GSO metadata and delivery time, then calls the address-family `queue_xmit` operation.

Connection setup uses `tcp_connect()`: it validates TCP-AO/MD5 state, rebuilds routing headers, initializes MSS/window/congestion state through `tcp_connect_init()`, allocates and queues a SYN, optionally sends Fast Open data via `tcp_send_syn_data()`, updates `snd_nxt`, records `TCP_MIB_ACTIVEOPENS`, and starts the retransmission timer. Listener-side SYN-ACKs are created by `tcp_make_synack()` and retransmitted by `tcp_rtx_synack()`.

Retransmission starts with `tcp_retransmit_skb()` or `tcp_xmit_retransmit_queue()`. The lower helper trims already-ACKed bytes, honors shrunk receive windows, splits oversized SKBs, clears ECN SYN bits on fallback, updates retransmission counters, handles alignment/headroom copy cases, and marks `TCPCB_EVER_RETRANS`. Queue retransmission walks the rb-tree from a hint, skips SACKed or already retransmitted packets, observes cwnd and TSQ, and updates PRR accounting.

Control-packet paths allocate header-only SKBs and call the same transmit engine: `tcp_send_ack()` and `__tcp_send_ack()` send pure ACKs, `tcp_send_active_reset()` emits RST, `tcp_send_fin()` appends or queues FIN, and `tcp_write_wakeup()`/`tcp_send_probe0()` send window and keepalive probes.

## Dependencies

This file depends heavily on TCP core state from `<net/tcp.h>`, ECN helpers from `<net/tcp_ecn.h>`, MPTCP and SMC option helpers, PSP enqueue metadata, proto memory accounting, socket/skbuff APIs, timers, workqueues, destination metrics, BPF sock_ops hooks, TCP-AO and TCP-MD5 conditionals, and IPv4/IPv6 queue-xmit/checksum operations.

## Integration Points

- Called by sendmsg, ACK processing, connect, timers, congestion recovery, and socket close paths throughout the TCP stack.
- Provides the transmit-side hooks consumed by `tcp_timer.c`: delayed ACK, write timer, loss probe, retransmit, keepalive, and probe0 flows.
- Integrates congestion-control modules through `tcp_ca_event()`, `tcp_current_ssthresh()`, `min_tso_segs`, `cong_control`, PRR/cwnd validation, and destination-selected congestion algorithms.
- Integrates optional protocol extensions: MPTCP, SMC, Fast Open, TCP-AO, TCP-MD5, AccECN, BPF header options, TSQ, pacing, and MTU probing.
- Hands completed SKBs to `ip_queue_xmit()` or `inet6_csk_xmit()` through the address-family ops table.

## Risks

- Option-space accounting is dense and order-sensitive; changing option ordering or size calculations can break interoperability, authentication offsets, BPF option placement, or AccECN/SACK coexistence.
- SKB fragmentation, trimming, coalescing, and retransmit rb-tree manipulation must keep sequence numbers, pcount, memory accounting, timestamp flags, SACK state, and retransmit hints consistent.
- TSQ and pacing rely on subtle socket reference and deferred-work rules; missing `sock_hold()`/`sk_free()` symmetry can leak or prematurely free sockets.
- Window and cwnd tests are tightly coupled to loss recovery, RTO, TLP, and MTU probing. Small changes can cause stalls, bursts, spurious retransmits, or failure to probe zero windows.
- TCP-AO/MD5 code must avoid sending unsigned segments when keys are required and must compute hashes after all header options are final.

## Test/Build Signals

- Build coverage is controlled by many config combinations: `CONFIG_IPV6`, `CONFIG_MPTCP`, `CONFIG_SMC`, `CONFIG_CGROUP_BPF`, `CONFIG_TCP_AO`, `CONFIG_TCP_MD5SIG`, and Fast Open support.
- Runtime counters reveal behavior: `TCP_MIB_OUTSEGS`, `TCP_MIB_RETRANSSEGS`, `TCP_MIB_OUTRSTS`, `LINUX_MIB_TCPORIGDATASENT`, `LINUX_MIB_TCPLOSSPROBES`, `LINUX_MIB_TCPRETRANSFAIL`, TSQ and zero-window MIBs, and SYN retransmission MIBs.
- Tracepoints include retransmit, reset, SYNACK retransmit, and TCP-AO no-key paths.
- Useful tests exercise active open, passive SYN-ACK, Fast Open data fallback, ACK-only sends, FIN/RST, zero-window probes, MTU probing, TLP, SACK recovery, TCP-AO/MD5, BPF sock_ops options, and IPv4/IPv6 transmit.

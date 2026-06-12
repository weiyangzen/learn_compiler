# Research: sources/linux/net/ipv4/tcp_timer.c

## Purpose

`tcp_timer.c` implements TCP's transmit-side timers: retransmission timeout, delayed ACK, zero-window probe, Fast Open SYNACK retransmission, keepalive, pacing-related compressed ACK kick, and timer initialization. It decides when to retransmit, abort, probe, defer work to socket release, or reschedule timers.

## Important APIs/Data Structures

- Timeout helpers include `tcp_clamp_rto_to_user_timeout()`, `tcp_clamp_probe0_to_user_timeout()`, `tcp_model_timeout()`, and `retransmits_timed_out()`.
- Error/resource helpers include `tcp_write_err()`, `tcp_out_of_resources()`, `tcp_orphan_retries()`, and `tcp_write_timeout()`.
- Timer handlers include `tcp_delack_timer_handler()`, `tcp_retransmit_timer()`, `tcp_write_timer_handler()`, `tcp_syn_ack_timeout()`, `tcp_set_keepalive()`, and `tcp_init_xmit_timers()`.
- Static timer callbacks are `tcp_delack_timer()`, `tcp_write_timer()`, `tcp_keepalive_timer()`, and `tcp_compressed_ack_kick()`.

## Control Flow

Delayed ACK handling starts in `tcp_delack_timer()`. It avoids locking if no ACK work is pending, otherwise locks the socket. If user code owns the socket, it sets `TCP_DELACK_TIMER_DEFERRED`; otherwise `tcp_delack_timer_handler()` sends compressed ACKs or a delayed ACK, updates ATO/pingpong state, and increments delayed ACK counters.

The write timer dispatches through `tcp_write_timer_handler()`. It checks `icsk_pending`, reschedules if not yet expired, refreshes TCP timestamps, and switches among RACK reordering timeout, TLP loss probe, retransmit timeout, and zero-window probe events.

`tcp_retransmit_timer()` handles RTO. It first services Fast Open SYNACK retransmission if a request sock is attached, ignores empty flight, treats zero-window retransmits as probes for non-orphan sockets, records timeout MIBs, applies write-timeout policy, enters loss, retransmits the queue head, and backs off or linearly adjusts RTO depending on thin-stream/SYN policy. It also updates MTU probing and blackhole detection through `tcp_write_timeout()`.

`tcp_probe_timer()` and `tcp_send_probe0()` policy enforce retry and `TCP_USER_TIMEOUT` behavior for zero-window probing. `tcp_keepalive_timer()` handles FIN_WAIT2 orphan death, keepalive probe counts, user timeout, and rescheduling. `tcp_init_xmit_timers()` wires the inet connection timers and TCP hrtimers.

## Dependencies

The file depends on TCP core state, ECN reset reasons, retransmit/output helpers from `tcp_output.c`, RACK recovery from `tcp_recovery.c`, Fast Open request state, MPTCP and TFO blackhole detection, BPF sock_ops RTO callbacks, sysctls, socket ownership/deferred callback flags, timers, hrtimers, and network namespace liveness checks.

## Integration Points

- Timer callbacks are installed by `tcp_init_xmit_timers()` during socket setup.
- Deferred timer work is completed by `tcp_release_cb()` in `tcp_output.c` when the user releases the socket lock.
- RTO and probe paths call transmit helpers such as `tcp_retransmit_skb()`, `tcp_xmit_retransmit_queue()`, `tcp_send_loss_probe()`, `tcp_send_probe0()`, `tcp_write_wakeup()`, and `tcp_rtx_synack()`.
- Namespace sysctls control retry boundaries, orphan handling, MTU probing, thin linear timeouts, SYN retries, and user timeouts.

## Risks

- Timeout calculations mix jiffies, microsecond timestamps, and user-specified milliseconds; unit conversion mistakes can cause premature aborts or long stalls.
- Orphan/resource handling intentionally violates ideal TCP persistence to defend memory; policy changes can affect DoS resistance and connection survival.
- Deferred timer flags require correct socket reference handling; missed `sock_hold()`/`sock_put()` balance can leak or use-after-free.
- RTO backoff interacts with SYN linear timeouts, thin streams, zero-window probes, MTU blackhole detection, and Fast Open; regressions can be highly state-specific.
- Keepalive and `TCP_USER_TIMEOUT` semantics must remain compatible with RFC persistence and application expectations.

## Test/Build Signals

- Build coverage should include Fast Open, MPTCP, BPF sock_ops, IPv6 debug logging, and normal TCP configs.
- Runtime counters include `LINUX_MIB_TCPTIMEOUTS`, `TCPABORTONTIMEOUT`, `TCPABORTONMEMORY`, delayed ACK counters, keepalive probes, recovery-failure MIBs, and SYN retransmission counters.
- Tests should cover delayed ACK deferral, RTO recovery and abort boundaries, zero-window persistence, orphan cleanup under pressure, Fast Open SYNACK retries, keepalive timeout, `TCP_USER_TIMEOUT`, thin-stream timeouts, and RACK/TLP timer dispatch.

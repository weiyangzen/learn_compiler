# Research: sources/linux/net/ipv4/tcp_bbr.c

## Purpose

`tcp_bbr.c` implements the TCP BBR congestion-control module. BBR models bottleneck bandwidth and minimum RTT rather than using loss as the primary congestion signal, then sets pacing rate and congestion window from that model. The file registers the `bbr` congestion-control algorithm, exposes diagnostic BBR info, and publishes BPF struct-ops kfuncs for selected BBR hooks.

## Important APIs/Data Structures

- `enum bbr_mode` defines the BBR state machine: `BBR_STARTUP`, `BBR_DRAIN`, `BBR_PROBE_BW`, and `BBR_PROBE_RTT`.
- `struct bbr` is the per-socket congestion-control private state stored in `inet_csk_ca(sk)`. It tracks the min-RTT filter, max-bandwidth filter, packet-timed round count, gain-cycle phase, pacing/cwnd gains, full-pipe detection, loss-recovery cwnd state, long-term bandwidth sampling for policers, idle restart, and ACK aggregation state.
- Constants such as `BW_SCALE`, `BBR_SCALE`, `bbr_high_gain`, `bbr_drain_gain`, `bbr_cwnd_gain`, `bbr_pacing_gain[]`, `bbr_min_rtt_win_sec`, and `bbr_probe_rtt_mode_ms` define BBR's fixed-point arithmetic and control-loop behavior.
- Rate and model helpers include `bbr_bw()`, `bbr_max_bw()`, `bbr_rate_bytes_per_sec()`, `bbr_bw_to_pacing_rate()`, `bbr_bdp()`, `bbr_inflight()`, and `bbr_packets_in_net_at_edt()`.
- Core update helpers include `bbr_update_bw()`, `bbr_update_ack_aggregation()`, `bbr_check_full_bw_reached()`, `bbr_check_drain()`, `bbr_update_min_rtt()`, `bbr_update_cycle_phase()`, `bbr_update_gains()`, and `bbr_update_model()`.
- Congestion-control hooks are `bbr_init()`, `bbr_main()`, `bbr_sndbuf_expand()`, `bbr_undo_cwnd()`, `bbr_cwnd_event_tx_start()`, `bbr_ssthresh()`, `bbr_min_tso_segs()`, `bbr_get_info()`, and `bbr_set_state()`.
- `tcp_bbr_cong_ops` registers the algorithm as `"bbr"` with `TCP_CONG_NON_RESTRICTED`, and the BTF kfunc id set exposes selected hooks for BPF `STRUCT_OPS`.

## Control Flow

Registration starts at `bbr_register()`, which asserts that `struct bbr` fits in `ICSK_CA_PRIV_SIZE`, registers BTF kfunc IDs, and registers the congestion-control ops with TCP. `bbr_unregister()` removes the congestion-control algorithm on module exit.

When a socket selects BBR, `bbr_init()` initializes bandwidth and min-RTT filters, pacing rate, round counters, startup mode, full-pipe state, long-term sampling, ACK aggregation state, and pacing status. During ACK processing, TCP calls `bbr_main()`, which updates the model from the current `rate_sample`, computes the active bandwidth estimate, writes a pacing rate with the mode-specific gain, and updates cwnd with recovery, BDP, quantization, and ACK-aggregation adjustments.

The BBR mode machine starts in `BBR_STARTUP` with high pacing and cwnd gains. `bbr_check_full_bw_reached()` watches non-app-limited rounds for insufficient bandwidth growth; once the pipe is considered full, `bbr_check_drain()` enters `BBR_DRAIN` and then `BBR_PROBE_BW` when inflight falls near estimated BDP. In `BBR_PROBE_BW`, `bbr_update_cycle_phase()` advances through the pacing-gain cycle to probe for bandwidth and drain queues. If the min-RTT filter expires, `bbr_update_min_rtt()` enters `BBR_PROBE_RTT`, caps cwnd near four packets, waits for a short duration and a packet-timed round, then restores mode and cwnd.

Loss and policer handling are layered on top of the model. `bbr_set_cwnd_to_recover_or_restore()` applies packet conservation during TCP loss recovery and restores prior cwnd afterward. `bbr_lt_bw_sampling()` starts after losses, measures long-term delivery rates over bounded round intervals, detects consistent lossy rates typical of token-bucket policers, and temporarily uses `lt_bw` with neutral pacing gain. `bbr_set_state()` treats RTO/loss entry as a round boundary and feeds long-term sampling.

## Dependencies

BBR depends on TCP congestion-control registration, `struct tcp_sock` delivery-rate accounting, `struct rate_sample`, minmax window filtering, pacing fields on `struct sock`, TCP cwnd helpers, loss-recovery state, inet_diag congestion-control info structs, random phase selection, BTF kfunc registration, and module infrastructure. It assumes lower layers honor `sk_pacing_rate` and that TCP provides valid delivery timestamps, delivered packet counts, loss counts, RTT samples, and app-limited markers.

## Integration Points

The main integration point is `tcp_register_congestion_control(&tcp_bbr_cong_ops)`, which allows users or sysctls to select `"bbr"` through normal TCP congestion-control mechanisms. TCP calls BBR hooks from ACK processing, loss-state changes, cwnd events, send-buffer sizing, TSO sizing, undo, and diagnostic paths. `bbr_get_info()` integrates with `TCP_CC_INFO`/inet_diag by filling `INET_DIAG_BBRINFO`. The BTF kfunc id set integrates BBR hooks with BPF struct-ops programs.

## Risks

BBR is arithmetic- and state-machine-sensitive. Fixed-point scaling in bandwidth, pacing-rate, BDP, and ACK-aggregation calculations must avoid overflow and truncation. Mode transitions depend on packet-timed rounds, app-limited filtering, loss samples, min-RTT expiry, and inflight estimates; small changes can cause persistent underutilization, queue growth, excessive loss, or unfairness. The `struct bbr` size must stay within `ICSK_CA_PRIV_SIZE`, and bitfield changes can silently affect state capacity.

Interaction with pacing is another risk: if lower layers do not pace as expected, `sk_pacing_rate`, EDT estimates, and TSO goals may not produce BBR's intended inflight behavior. Long-term policer detection can misclassify app-limited or noisy flows if sampling reset conditions are weakened. Diagnostic and BPF exposure must remain aligned with registered hooks and module ownership.

## Test/Build Signals

Build signals include successful module compilation with BTF support, passing `BUILD_BUG_ON(sizeof(struct bbr) > ICSK_CA_PRIV_SIZE)`, and successful registration of the BTF kfunc id set plus TCP congestion-control ops. Runtime signals include selecting `bbr` via `TCP_CONGESTION` or sysctl, observing nonzero BBR info through inet_diag/`TCP_CC_INFO`, pacing-rate updates on ACKs, expected STARTUP to DRAIN to PROBE_BW transitions, periodic PROBE_RTT behavior, cwnd restoration after recovery, and stable behavior under app-limited, lossy, and policer-shaped traffic.

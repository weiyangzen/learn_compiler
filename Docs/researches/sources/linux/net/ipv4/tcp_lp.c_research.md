# Research: sources/linux/net/ipv4/tcp_lp.c

## Purpose

`tcp_lp.c` implements the TCP Low Priority congestion-control algorithm as a loadable TCP congestion-control module named `lp`. TCP-LP tries to use only excess bandwidth by estimating one-way delay from TCP timestamps, detecting early congestion before loss, and reducing the congestion window aggressively when delay leaves the low-priority threshold.

## Important APIs and Data Structures

- `struct lp` is the per-socket congestion-control private state stored in `inet_csk_ca(sk)`. It tracks state flags, smoothed one-way delay, min/max one-way delay, remote timestamp frequency estimate, local/remote timestamp references, the last active drop time, and the current inference interval.
- `enum tcp_lp_state` defines flags for valid remote-HZ estimate, valid OWD estimate, threshold membership, and inference membership.
- `tcp_lp_init()` initializes all per-flow TCP-LP state and sets min/max delay sentinels.
- `tcp_lp_cong_avoid()` delegates additive increase to Reno only when the flow is not inside an inference period.
- `tcp_lp_remote_hz_estimator()` estimates the peer timestamp clock rate from received TCP timestamp values and echoed local timestamps.
- `tcp_lp_owd_calculator()` converts timestamp observations into a relative one-way delay value when the remote HZ estimate is valid.
- `tcp_lp_rtt_sample()` updates min/max OWD and the smoothed OWD estimator.
- `tcp_lp_pkts_acked()` is the ACK-sample callback that updates delay state, computes threshold/inference decisions, and actively reduces `snd_cwnd`.
- `tcp_lp` is the `struct tcp_congestion_ops` registered under name `"lp"`.

## Control Flow

Module registration calls `tcp_lp_register()`, verifies that `struct lp` fits in `ICSK_CA_PRIV_SIZE`, and registers `tcp_lp` with the TCP congestion-control registry. On removal, `tcp_lp_unregister()` unregisters it.

For each socket using `lp`, `tcp_lp_init()` clears the flags, delay estimates, timestamp references, and drop/inference state. During congestion avoidance, `tcp_lp_cong_avoid()` only lets Reno increase the congestion window if `LP_WITHIN_INF` is clear. This makes the algorithm pause normal growth while it believes a prior delay signal is still relevant.

ACK processing begins in `tcp_lp_pkts_acked()`. If the ACK sample has an RTT, `tcp_lp_rtt_sample()` computes a relative OWD. That path first calls `tcp_lp_remote_hz_estimator()`, which compares current and previous TCP timestamp observations, smooths the remote HZ estimate, updates the validity flag, and records new reference timestamps. If valid, `tcp_lp_owd_calculator()` calculates absolute relative OWD from scaled remote and echoed local timestamps and marks OWD validity.

Once OWD is valid, `tcp_lp_rtt_sample()` updates `owd_min`, `owd_max`, `owd_max_rsv`, and `sowd` using a 7/8 old plus 1/8 new smoothing rule. `tcp_lp_pkts_acked()` then computes an inference interval as three times the positive delta between the local TCP timestamp and echoed timestamp, marks whether the connection is still within the last drop's inference period, and marks whether smoothed OWD is below `owd_min + 15% * (owd_max - owd_min)`.

If the flow is still within the threshold, TCP-LP leaves the window unchanged. If it is outside, it resets min/max bounds around the current smoothed OWD, reduces `snd_cwnd` to one packet if still inside inference, otherwise halves it, and records `last_drop`.

## Dependencies

This file depends mainly on the TCP congestion-control framework in `<net/tcp.h>`, including `struct tcp_congestion_ops`, `inet_csk_ca()`, `tcp_sk()`, `tcp_reno_cong_avoid()`, `tcp_reno_ssthresh()`, `tcp_reno_undo_cwnd()`, `tcp_snd_cwnd()`, `tcp_snd_cwnd_set()`, `tcp_time_stamp_ts()`, TCP timestamp receive options, and `struct ack_sample`. It also depends on module registration macros from `<linux/module.h>`.

## Integration Points

- Registers as a pluggable congestion-control algorithm named `lp`.
- Uses Reno for baseline slow growth, ssthresh, and undo behavior.
- Consumes ACK timing through the `pkts_acked` callback rather than modifying the main TCP input path.
- Relies on negotiated TCP timestamps; without valid timestamp observations, delay inference stays disabled.

## Risks

- The OWD calculation uses integer scaling with `LP_RESOL / remote_hz`; if `remote_hz` is large relative to `LP_RESOL`, precision can collapse.
- Delay thresholds are derived from historical min/max values. Stale extrema can make the threshold too permissive or too aggressive; the code contains a FIXME about resetting min/max after congestion events.
- The algorithm directly sets `snd_cwnd` to one during inference, which can sharply reduce throughput and may interact poorly with modern pacing, offload, or application-limited flows.
- Timestamp validity is essential. Peers without useful timestamps or with unusual timestamp clock behavior will not produce meaningful LP signals.

## Test and Build Signals

- Build requires the module to fit `struct lp` within `ICSK_CA_PRIV_SIZE`, enforced by `BUILD_BUG_ON()`.
- Runtime smoke tests should verify that `tcp_register_congestion_control()` exposes `lp`, sockets can select it, and transfers still progress with TCP timestamps enabled.
- Useful behavioral checks include comparing cwnd evolution against Reno under increasing queue delay, verifying no cwnd growth during `LP_WITHIN_INF`, and confirming graceful fallback when ACK samples lack valid RTT or timestamp data.

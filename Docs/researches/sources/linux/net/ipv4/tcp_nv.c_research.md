# Research: sources/linux/net/ipv4/tcp_nv.c

## Purpose

`tcp_nv.c` implements the TCP NV congestion-control algorithm as a module named `nv`. TCP-NV is a congestion-avoidance algorithm intended mainly for data-center environments where NV flows can use queue buildup and rate/RTT observations to detect congestion before loss. It adjusts congestion-window growth and reduction around an estimated ideal cwnd for the current throughput and minimum RTT.

## Important APIs and Data Structures

- File-scope module parameters tune the algorithm: `nv_pad`, `nv_reset_period`, `nv_min_cwnd`, `nv_cong_dec_mult`, `nv_ssthresh_factor`, `nv_rtt_factor`, `nv_loss_dec_factor`, growth-rate factors, evaluation-call thresholds, stop-RTT count, and minimum RTT count.
- `struct tcpnv` is the per-socket congestion-control state in `inet_csk_ca(sk)`. It stores min-RTT reset timing, cwnd growth factor, growth/reset/catchup flags, evaluation counters, adaptive minimum cwnd, last/min/new RTT, optional BPF-provided base RTT and lower bound, max observed rate in the current RTT, RTT sequence boundary, last acknowledged sequence, and no-congestion count.
- `tcpnv_init()` initializes state and optionally asks a BPF sock-ops program for `BPF_SOCK_OPS_BASE_RTT`.
- `tcpnv_cong_avoid()` controls cwnd growth when allowed by NV state.
- `tcpnv_recalc_ssthresh()` computes loss ssthresh using `nv_loss_dec_factor`.
- `tcpnv_state()` reacts to TCP congestion-control state transitions.
- `tcpnv_acked()` performs the main RTT/rate/congestion decision logic on ACK samples.
- `tcpnv_get_info()` exports Vegas-compatible diagnostic info through inet diag.
- `tcpnv` is the registered `struct tcp_congestion_ops` named `"nv"`.

## Control Flow

At module load, `tcpnv_register()` verifies `struct tcpnv` fits within `ICSK_CA_PRIV_SIZE` and registers the congestion-control operations. Unload unregisters the algorithm.

Socket initialization calls `tcpnv_reset()` and then checks for a BPF-provided base RTT. If available, that value becomes an upper bound and an 80% lower bound for later min-RTT filtering. The initializer enables cwnd growth, schedules an early min-RTT reset, sets min RTT sentinels, initializes `nv_min_cwnd`, clears catchup, and starts with Reno-like growth factor zero.

`tcpnv_cong_avoid()` first requires `tcp_is_cwnd_limited()` and `nv_allow_cwnd_growth`. It runs slow start when applicable, then calls `tcp_cong_avoid_ai()` with a count derived from `cwnd_growth_factor`: negative factors slow growth below one packet per RTT, while non-negative factors use Reno or faster/slower shifted counts.

Loss or recovery state enters `tcpnv_state()`. Loss, CWR, and recovery mark the algorithm for reset once TCP returns open and stop cwnd growth. Loss also resets positive growth factors back to Reno and may decrease the growth factor into slower-than-Reno territory. Returning to `TCP_CA_Open` after `nv_reset` calls `tcpnv_reset()`.

`tcpnv_acked()` is the core. It ignores duplicate/no-RTT samples and non-open/disorder CA states. It exits catchup mode when cwnd reaches `nv_min_cwnd`, tracks bytes acknowledged since the prior call, and skips samples with zero in-flight data. It computes a moving average RTT when `nv_rtt_factor` is positive, then estimates a rate from in-flight bytes and RTT, remembering the maximum rate in the current RTT. It bounds RTT with optional BPF base/lower values, updates current and future min RTTs, and periodically rotates min RTT using randomized reset intervals while decaying the adaptive minimum cwnd.

Once ACK progress crosses `nv_rtt_start_seq`, NV evaluates one RTT worth of observations. If too few samples arrived and enough bytes were acknowledged, it treats small cwnd/offload/coalescing as under-sampling, raises adaptive `nv_min_cwnd`, moves the RTT boundary forward, and allows growth. Otherwise it computes `cwnd_by_slope = max_rate * min_rtt / (80000 * mss)` and `max_win = cwnd_by_slope + nv_pad`.

If current cwnd exceeds `max_win`, NV requires enough RTTs and ACK samples before declaring congestion, especially while ssthresh is still infinite. On congestion it disables growth, sets ssthresh from `max_win`, and reduces cwnd either proportionally to the gap or directly to `max_win`. If cwnd is below `max_win - nv_pad_buffer`, and enough samples exist, it enables growth, counts no-congestion decisions, and may increase the growth factor according to configured positive or negative growth-rate thresholds. After a decision it resets per-RTT counters and enforces the file-scope `nv_min_cwnd`.

`tcpnv_get_info()` maps selected state into `struct tcpvegas_info` when inet diag requests Vegas info, allowing common delay-based CC diagnostics.

## Dependencies

This file depends on the TCP congestion-control framework, ACK sampling, TCP cwnd helpers, jiffies/time comparisons, random bytes, 64-bit division helpers, BPF sock-ops base RTT callback, and inet diag Vegas info structures. It reuses Reno undo behavior and TCP generic slow-start/additive-increase helpers.

## Integration Points

- Registers as congestion-control algorithm `"nv"`.
- Consumes ACK timing through `.pkts_acked`, controls growth through `.cong_avoid`, responds to loss/recovery through `.set_state`, and exposes diagnostics through `.get_info`.
- Can receive deployment-specific base RTT from BPF via `tcp_call_bpf(sk, BPF_SOCK_OPS_BASE_RTT, ...)`.
- Reports info through the `INET_DIAG_VEGASINFO` extension even though the algorithm is NV.

## Risks

- NV assumes RTT and in-flight samples are meaningful. Large NIC coalescing, LRO/TSO effects, delayed ACK behavior, or sparse ACK callbacks can distort rate and queue estimates.
- The algorithm is intended for environments where most competing flows use similar congestion avoidance. Mixed loss-based and delay-based traffic can be unfair.
- Many module parameters interact. Poor thresholds can prevent growth, overreact to noise, or keep cwnd too high after queue buildup.
- The rate calculation uses fixed scaling and `u32` truncation after 64-bit division; extreme values need careful bounds reasoning.
- Optional BPF base RTT bounds can improve stability but can also mask real RTT changes if the supplied value is wrong.

## Test and Build Signals

- Build verifies private-state size with `BUILD_BUG_ON(sizeof(struct tcpnv) > ICSK_CA_PRIV_SIZE)`.
- Runtime smoke tests should select congestion control `nv`, verify connections grow from slow start, and confirm loss transitions reduce ssthresh/cwnd.
- Behavioral tests should inspect cwnd under controlled RTT/queue buildup, verify min-RTT reset rotation, test BPF-provided base RTT, validate inet diag Vegas info fields, and compare behavior under sparse ACK/coalescing conditions.

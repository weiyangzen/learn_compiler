# Research: sources/linux/net/ipv4/tcp_cubic.c

## Purpose
`tcp_cubic.c` implements CUBIC TCP, the default high-speed TCP congestion-control family in many Linux configurations. It uses a cubic growth function around the previous maximum cwnd, optional TCP friendliness, and Hybrid Slow Start to leave slow start before excessive queueing develops.

## Important APIs/data structures
- `struct bictcp` stores CUBIC state in `inet_csk_ca(sk)`: cubic counters, `last_max_cwnd`, origin point, `bic_K`, delay minima, epoch tracking, ACK counts, TCP-friendly cwnd estimate, and HyStart round/sample fields.
- Module parameters include `fast_convergence`, `beta`, `initial_ssthresh`, read-only `bic_scale`, `tcp_friendliness`, `hystart`, `hystart_detect`, `hystart_low_window`, and `hystart_ack_delta_us`.
- Precomputed globals `cube_rtt_scale`, `beta_scale`, and `cube_factor` reduce per-ACK cost.
- `cubictcp` is a `struct tcp_congestion_ops` named `"cubic"`.
- BTF kfunc registration exposes selected CUBIC callbacks to `BPF_PROG_TYPE_STRUCT_OPS`.

## Control flow
`cubictcp_register()` checks private-state size, precomputes scale factors, registers BTF kfunc IDs, then registers the algorithm. Per-flow `cubictcp_init()` clears state and sets up HyStart. `cubictcp_cong_avoid()` requires a cwnd-limited sender, runs slow start if needed, then updates CUBIC `cnt` and applies `tcp_cong_avoid_ai()`. `bictcp_update()` starts a new epoch when necessary, computes the cubic target from elapsed time, origin point, and `K`, applies TCP-friendly correction, and caps growth to at most one packet per two ACKed packets. Loss calls `cubictcp_recalc_ssthresh()`, which ends the epoch, updates `last_max_cwnd`, and returns beta-scaled ssthresh. ACK samples update minimum delay and run `hystart_update()` during slow start.

## Dependencies
The file depends on Linux TCP congestion helpers, math64 division, BTF/kfunc infrastructure, TCP timestamps, pacing rate data for HyStart ACK-delay compensation, module parameters, and MIB statistic counters for HyStart detection.

## Integration points
CUBIC integrates with `tcp_cong.c` through the congestion-control registry and with BPF through `register_btf_kfunc_id_set()`. TCP invokes CUBIC through `.init`, `.ssthresh`, `.cong_avoid`, `.set_state`, `.cwnd_event_tx_start`, and `.pkts_acked`. The `.cwnd_event_tx_start` callback shifts the epoch after app-limited idle periods so growth remains aligned to the cubic curve.

## Risks
Scaling math assumes cwnd below roughly one million packets and bounds around RTT and `HZ`; changes to `bic_scale`, time conversion, or `cube_factor` can destabilize growth. HyStart uses timing thresholds affected by pacing, GSO size, and ACK aggregation. Registration now depends on BTF kfunc registration succeeding; failure prevents the congestion-control module from registering.

## Test/build signals
Build coverage should include `CONFIG_TCP_CONG_CUBIC`, BTF, and BPF struct-ops support. Runtime signals include selecting `cubic`, validating HyStart MIB counters, observing loss backoff to beta-scaled ssthresh, checking idle restart behavior, and running BPF struct-ops/kfunc tests that rely on the exposed CUBIC callbacks.

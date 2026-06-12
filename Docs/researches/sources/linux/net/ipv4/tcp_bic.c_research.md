# Research: sources/linux/net/ipv4/tcp_bic.c

## Purpose
`tcp_bic.c` implements the BIC TCP congestion-control module. BIC behaves like Reno for small congestion windows, then uses binary-increase probing around the last maximum congestion window to support high-bandwidth, long-delay paths.

## Important APIs/data structures
- `struct bictcp` is stored in `inet_csk_ca(sk)` and tracks `cnt`, `last_max_cwnd`, `last_cwnd`, `last_time`, `epoch_start`, and a delayed-ACK ratio estimate.
- Module parameters tune behavior: `fast_convergence`, `max_increment`, `low_window`, `beta`, `initial_ssthresh`, and `smooth_part`.
- `bictcp` is a `struct tcp_congestion_ops` named `"bic"` with `.init`, `.ssthresh`, `.cong_avoid`, `.set_state`, `.undo_cwnd`, and `.pkts_acked`.
- Registration is through `tcp_register_congestion_control()` and cleanup through `tcp_unregister_congestion_control()`.

## Control flow
Initialization resets all per-flow BIC state and optionally overrides `snd_ssthresh`. On ACK processing, `bictcp_cong_avoid()` first requires `tcp_is_cwnd_limited()`, runs core slow start when appropriate, then calls `bictcp_update()` to compute `ca->cnt`, the ACK interval for one cwnd increment. `bictcp_update()` uses Reno-like growth below `low_window`, binary search below `last_max_cwnd`, and linear or smoothed probing above it. On loss, `bictcp_recalc_ssthresh()` resets the epoch, updates `last_max_cwnd` using fast convergence when enabled, and returns either Reno halving or scaled `beta` backoff. `bictcp_state()` fully resets BIC state on `TCP_CA_Loss`. `bictcp_acked()` smooths the observed packets-per-ACK ratio while in `TCP_CA_Open`.

## Dependencies
The file depends on TCP core helpers from `<net/tcp.h>`, including `tcp_slow_start()`, `tcp_cong_avoid_ai()`, `tcp_reno_undo_cwnd()`, `tcp_is_cwnd_limited()`, `tcp_in_slow_start()`, `tcp_snd_cwnd()`, and `inet_csk_ca()`. It also uses Linux module parameter and module lifecycle APIs.

## Integration points
BIC plugs into the global congestion-control registry managed by `tcp_cong.c`. The TCP transmit ACK path invokes its `cong_avoid`, `ssthresh`, `set_state`, and `pkts_acked` callbacks through `icsk_ca_ops`. Its private state must fit in `ICSK_CA_PRIV_SIZE`, enforced at module registration with `BUILD_BUG_ON`.

## Risks
The algorithm is sensitive to module parameter bounds; this file does not validate `beta`, `max_increment`, or `smooth_part`, so invalid runtime values can distort growth and backoff. The delayed-ACK estimate directly divides `cnt`, so very unusual ACK patterns can change aggressiveness. BIC also relies on jiffies-based throttling in `bictcp_update()`, which can hide rapid changes within `HZ / 32`.

## Test/build signals
Build coverage should include `CONFIG_TCP_CONG_BIC` as a module or built-in and verify the private state size assertion. Runtime smoke tests can load `tcp_bic`, select `bic` via `net.ipv4.tcp_congestion_control`, and check that connections progress through slow start, congestion avoidance, loss backoff, and module unload without registry leaks.

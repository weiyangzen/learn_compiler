# Research: sources/linux/net/ipv4/tcp_htcp.c

## Purpose
`tcp_htcp.c` implements H-TCP, a high-speed and long-distance congestion-control algorithm. It adapts additive increase based on elapsed time since congestion and optionally scales behavior with RTT and bandwidth-switch heuristics.

## Important APIs/data structures
- `struct htcp` stores fixed-point `alpha` and `beta`, mode-switch state, ACK counters, RTT extrema, last congestion timestamps, undo snapshots, and bandwidth estimation fields.
- Module parameters `use_rtt_scaling` and `use_bandwidth_switch` toggle optional algorithm features.
- `measure_achieved_throughput()` is the `.pkts_acked` callback and updates RTT and throughput estimates.
- `htcp_param_update()` computes beta and alpha at congestion events.
- `htcp` is registered as congestion-control name `"htcp"`.

## Control flow
`htcp_init()` clears private state and seeds Reno-like alpha and minimum beta. ACK samples update packet counts, RTT minima/maxima, and bandwidth estimates while the connection is open or disordered. On congestion, `htcp_recalc_ssthresh()` calls `htcp_param_update()`, which updates beta based on bandwidth stability and RTT ratio, updates alpha based on time since congestion and optional RTT scaling, and decays max RTT memory. `htcp_cong_avoid()` requires a cwnd-limited flow, uses core slow start when below ssthresh, and otherwise increments cwnd when the fixed-point alpha-scaled ACK counter crosses the current cwnd. State transitions reset congestion timing on CWR, Recovery, and Loss, and undo handling can restore prior congestion timing after spurious loss recovery.

## Dependencies
The file depends on TCP core helpers, jiffies timing, module parameter APIs, and the congestion-control registry. It reuses `tcp_reno_undo_cwnd()` for undo and uses TCP ACK sample RTT in microseconds converted to jiffies.

## Integration points
H-TCP plugs into `tcp_cong.c` as a `struct tcp_congestion_ops` provider. TCP calls its `.pkts_acked` before congestion-control growth decisions, allowing throughput and RTT state to influence later `.ssthresh` and `.cong_avoid` behavior. State callbacks integrate with TCP CA state transitions.

## Risks
The algorithm mixes jiffies, RTT measurements, fixed-point arithmetic, and bandwidth estimation; unit mistakes can create aggressive or stalled growth. `minRTT` begins at zero, so code paths must guard division and scaling until samples arrive. Undo state must be carefully reset to avoid carrying stale congestion timestamps across real loss events.

## Test/build signals
Build signals include `CONFIG_TCP_CONG_HTCP`, the private-state size assertion, and `BETA_MIN < BETA_MAX`. Runtime tests should validate module parameter toggles, RTT sample collection, bandwidth-switch behavior, alpha growth over time since last congestion, beta changes after congestion, undo handling after spurious recovery, and module unload.

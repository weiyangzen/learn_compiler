# Research: sources/linux/net/ipv4/tcp_illinois.c

## Purpose
`tcp_illinois.c` implements TCP Illinois, a loss- and delay-based congestion-control algorithm for high-speed networks. It adapts additive increase `alpha` and multiplicative decrease `beta` based on observed queuing delay while staying Reno-like for small windows.

## Important APIs/data structures
- `struct illinois` stores RTT sums/counts, base and max RTTs, current RTT-round end sequence, fixed-point alpha and beta, ACKed packet count, and hysteresis flags for low-delay periods.
- Constants define alpha scaling, beta scaling, minimum/maximum alpha and beta, and an RTT clamp to avoid overflow.
- Module parameters `win_thresh` and `theta` control when adaptive sizing begins and how many low-delay RTTs are required before full growth resumes.
- `tcp_illinois_info()` exports Vegas-style inet_diag information.
- `tcp_illinois` is registered as congestion-control name `"illinois"`.

## Control flow
Initialization sets alpha to maximum, beta to Reno base, seeds base RTT high, and starts an RTT round. ACK samples update the most recent packets-acked count, clamp bogus RTTs, track minimum and maximum RTT, and accumulate per-round RTT sums. `tcp_illinois_cong_avoid()` updates alpha/beta once an ACK passes `end_seq`, then requires cwnd-limited operation. Slow start delegates to core slow start; congestion avoidance increments `snd_cwnd_cnt` by the observed ACKed packets and raises cwnd according to fixed-point `alpha / cwnd`. On loss, `tcp_illinois_ssthresh()` subtracts `cwnd * beta`, while `tcp_illinois_state()` resets alpha, beta, and RTT hysteresis on `TCP_CA_Loss`.

## Dependencies
The file depends on TCP ACK sample delivery, cwnd helpers, Reno undo, inet_diag types, `do_div()` for average RTT calculation, module parameters, and the congestion-control registry.

## Integration points
Illinois registers through `tcp_cong.c` and is driven by TCP `.pkts_acked`, `.cong_avoid`, `.ssthresh`, `.set_state`, and `.get_info` callbacks. Its diagnostic callback fills `INET_DIAG_VEGASINFO`, allowing existing Vegas-style tooling to inspect RTT state even though the algorithm is Illinois.

## Risks
Delay-derived alpha and beta depend on good RTT sampling. If `max_rtt` and `base_rtt` do not represent current path conditions, the algorithm can become too aggressive or too conservative; a TODO notes max RTT aging. `cnt_rtt` must be nonzero before average delay is computed. The `win_thresh` and `theta` module parameters are not validated, so unusual values can disable or distort adaptive behavior.

## Test/build signals
Build coverage should include `CONFIG_TCP_CONG_ILLINOIS` and the private-state size assertion. Runtime tests should verify RTT sample accumulation, alpha/beta updates after each RTT round, Reno-like behavior below `win_thresh`, loss reset behavior, inet_diag Vegas info export, and module registration/unregistration as `illinois`.

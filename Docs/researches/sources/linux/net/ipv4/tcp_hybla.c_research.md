# Research: sources/linux/net/ipv4/tcp_hybla.c

## Purpose
`tcp_hybla.c` implements TCP Hybla, a congestion-control algorithm intended for heterogeneous networks where long RTT flows need compensation. It computes a rho factor from observed RTT relative to a reference RTT and uses that factor to scale slow-start and congestion-avoidance growth.

## Important APIs/data structures
- `struct hybla` stores enable state, fractional cwnd accumulator, rho and rho-squared values in integer and fixed-point forms, and the minimum observed smoothed RTT.
- Module parameter `rtt0` defines the reference RTT in milliseconds, defaulting to 25 ms.
- `hybla_recalc_param()` derives rho values from `tp->srtt_us / rtt0`.
- `hybla_fraction()` approximates fractional powers used during slow start.
- `tcp_hybla` is registered as congestion-control name `"hybla"`.

## Control flow
Initialization clears state, enables Hybla, sets cwnd to 2, clamps cwnd to 65535, computes rho from initial SRTT, records the minimum RTT, and sets cwnd to rho. On each ACK, `hybla_cong_avoid()` refreshes rho when a new lower SRTT appears, requires a cwnd-limited sender, and falls back to Reno when the CA state is not open. In slow start it computes a fixed-point increment approximating `2^rho - 1`; in congestion avoidance it computes `rho^2 / cwnd`. Fractional increments are accumulated in `snd_cwnd_cents`, and cwnd is clamped to ssthresh during slow start and to `snd_cwnd_clamp` always. `hybla_state()` enables Hybla only in `TCP_CA_Open`.

## Dependencies
The file depends on TCP cwnd helpers, SRTT storage, Reno ssthresh/undo helpers, module parameters, and the congestion-control registry. It uses only per-socket private state and no dynamic allocation.

## Integration points
Hybla is a standard congestion-control module registered through `tcp_cong.c`. TCP invokes `.init`, `.ssthresh`, `.undo_cwnd`, `.cong_avoid`, and `.set_state` through `icsk_ca_ops`. Its state callback connects TCP CA state transitions to whether Hybla-specific growth or Reno fallback is used.

## Risks
`rtt0` is runtime writable and not validated against zero; a zero or nonsensical value would break rho calculation. Growth uses approximations and bit shifts, including `1 << min(ca->rho, 16U)`, so extreme RTT ratios can produce large slow-start increments. Initializing cwnd from rho can alter early connection behavior substantially.

## Test/build signals
Build coverage should include `CONFIG_TCP_CONG_HYBLA` and the private-state size assertion. Runtime tests should load/select `hybla`, vary `rtt0`, verify rho recalculation on lower RTT samples, confirm Reno fallback outside `TCP_CA_Open`, check slow-start and congestion-avoidance growth under cwnd clamps, and unload the module cleanly.

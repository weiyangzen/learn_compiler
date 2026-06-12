# Research: sources/linux/net/ipv4/tcp_scalable.c

## Purpose

`tcp_scalable.c` implements the Scalable TCP congestion-control module. It uses a fixed additive increase target and a multiplicative decrease of one eighth, producing more aggressive growth than Reno on large bandwidth-delay paths.

## Important APIs/Data Structures

- `TCP_SCALABLE_AI_CNT` sets the additive increase divisor to 100 packets.
- `TCP_SCALABLE_MD_SCALE` sets the multiplicative decrease shift to 3, equivalent to reducing cwnd by one eighth.
- `tcp_scalable_cong_avoid()` is the congestion-avoidance callback.
- `tcp_scalable_ssthresh()` computes the post-loss slow-start threshold.
- `struct tcp_congestion_ops tcp_scalable` registers callbacks under the name `"scalable"`.

## Control Flow

When ACKs arrive, the TCP core calls `tcp_scalable_cong_avoid()`. If the sender is not cwnd-limited, it does nothing. In slow start it first calls `tcp_slow_start()` and returns if all ACKed data was consumed by slow start. Otherwise it calls `tcp_cong_avoid_ai()` with `min(cwnd, 100)` as the additive-increase denominator.

On loss, `tcp_scalable_ssthresh()` returns `max(cwnd - cwnd/8, 2)`. Module init registers the congestion-control ops with TCP; module exit unregisters them.

## Dependencies

The file depends on `<linux/module.h>` and `<net/tcp.h>`, especially TCP congestion-control registration, Reno undo, cwnd-limited checks, slow start, and additive-increase helpers.

## Integration Points

- Available to TCP through `tcp_register_congestion_control()`.
- Uses the common congestion-control private interface but needs no per-flow private structure.
- Relies on core TCP for state transitions, undo behavior, and cwnd accounting.

## Risks

- The algorithm is intentionally aggressive and may be unfair versus Reno/CUBIC in mixed environments.
- It only checks `tcp_is_cwnd_limited()` before increasing; if cwnd-limited detection is wrong, growth can be suppressed or excessive.
- No private state means behavior is simple, but it cannot adapt to RTT or delivery-rate measurements.

## Test/Build Signals

- Module build should produce a congestion-control module named `scalable`.
- Registration failure would make the algorithm unavailable through TCP congestion-control selection.
- Runtime tests should verify cwnd increase in slow start and avoidance, one-eighth decrease on loss, Reno undo wiring, and selection by the `"scalable"` name.

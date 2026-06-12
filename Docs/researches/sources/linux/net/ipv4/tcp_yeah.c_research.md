# Research: sources/linux/net/ipv4/tcp_yeah.c

## Purpose

`tcp_yeah.c` implements YeAH TCP, a hybrid congestion-control algorithm that combines Scalable TCP-style fast growth with Vegas-style queue estimation. It switches toward Reno behavior when it detects queue buildup or competition and uses queue estimates to choose loss reductions.

## Important APIs/Data Structures

- YeAH constants define queue, reduction, competition, and reset thresholds: `TCP_YEAH_ALPHA`, `GAMMA`, `DELTA`, `EPSILON`, `PHY`, `RHO`, and `ZETA`.
- `struct yeah` embeds `struct vegas` as its first field and adds `lastQ`, `doing_reno_now`, `reno_count`, and `fast_count`.
- `tcp_yeah_init()`, `tcp_yeah_cong_avoid()`, and `tcp_yeah_ssthresh()` are YeAH-specific callbacks.
- The congestion ops reuse Vegas callbacks for state, cwnd events, info export, and RTT sampling.

## Control Flow

Initialization calls `tcp_vegas_init()`, clears YeAH mode counters, sets `reno_count` to 2, and clamps maximum cwnd to keep multiplicative-decrease arithmetic safe.

For each ACK, `tcp_yeah_cong_avoid()` first requires cwnd-limited sending. It runs slow start if applicable, then grows cwnd using Scalable TCP additive increase unless `doing_reno_now` is active, in which case it uses Reno additive increase. At RTT boundaries detected with the embedded Vegas `beg_snd_nxt`, it uses Vegas RTT samples to estimate queue occupancy. Excess queue or RTT inflation triggers early decongestion, possible cwnd reduction toward `reno_count`, increased `reno_count`, and `doing_reno_now`. Low queue increments `fast_count`, may reset `reno_count`, and returns to fast mode.

On loss, `tcp_yeah_ssthresh()` reduces by the last queue estimate when the flow has not spent enough consecutive RTTs in Reno mode, bounded by configured fractions of cwnd. If YeAH has been in Reno mode long enough, it halves cwnd. It resets `fast_count`, halves `reno_count`, and returns the new threshold.

## Dependencies

The file depends on TCP congestion-control APIs, Reno and additive-increase helpers, module support, and `tcp_vegas.h`/`tcp_vegas.c` exported helpers for RTT sampling and diagnostics.

## Integration Points

- Registered as congestion-control algorithm `"yeah"`.
- Reuses Vegas `pkts_acked`, `set_state`, `cwnd_event`, `cwnd_event_tx_start`, and `get_info`, so the embedded `struct vegas` must remain first in `struct yeah`.
- Uses TCP core cwnd-limited checks, slow start, ssthresh updates, and private congestion-control storage.

## Risks

- Correctness depends on `struct vegas` being the first field; changing the layout would break reused Vegas helpers.
- Queue estimation inherits Vegas sensitivity to RTT sample quality and stale base RTT.
- Mode switching thresholds are heuristic and can cause unfairness, underutilization, or oscillation depending on path and competing flows.
- The cwnd clamp adjustment is defensive; removing it could overflow YeAH reduction math for very large cwnds.

## Test/Build Signals

- Build should pass `BUILD_BUG_ON(sizeof(struct yeah) > ICSK_CA_PRIV_SIZE)`.
- Runtime tests should verify Scalable-vs-Reno growth mode switching, queue-triggered early decongestion, loss ssthresh bounds, Vegas info export, idle/state restart through reused Vegas callbacks, and selection by `"yeah"`.

# Research: sources/linux/net/ipv4/tcp_westwood.c

## Purpose

`tcp_westwood.c` implements TCP Westwood+ congestion control. Westwood estimates available bandwidth from ACK progress and uses `bandwidth * RTTmin` to set cwnd/ssthresh after loss or CWR, while otherwise using Reno probing.

## Important APIs/Data Structures

- `struct westwood` stores bandwidth estimates, RTT-window start, byte counters, ACK accounting, current RTT, minimum RTT, and reset flags.
- Constants `TCP_WESTWOOD_RTT_MIN` and `TCP_WESTWOOD_INIT_RTT` bound the bandwidth-estimation window and initial RTT.
- Core callbacks are `tcp_westwood_init()`, `tcp_westwood_pkts_acked()`, `tcp_westwood_ack()`, `tcp_westwood_event()`, and `tcp_westwood_info()`.
- `struct tcp_congestion_ops tcp_westwood` registers the `"westwood"` algorithm.

## Control Flow

Initialization clears bandwidth and ACK counters, sets conservative RTT defaults, starts a measurement window, and records initial `snd_una`. `tcp_westwood_pkts_acked()` stores the latest positive RTT sample in jiffies.

ACK processing uses fast or slow accounting. Fast-path ACKs call `westwood_fast_bw()`, which updates the measurement window, adds newly ACKed bytes from `snd_una`, advances `snd_una`, and updates `rtt_min`. Slow-path ACKs call `westwood_acked_count()` to account for duplicate, delayed, or partial ACKs before adding bytes to the bandwidth sample.

When a measurement window longer than max(current RTT, 50 ms) elapses, `westwood_filter()` updates an unsmoothed bandwidth estimate and then a smoothed bandwidth estimate. On `CA_EVENT_COMPLETE_CWR`, Westwood sets ssthresh and cwnd to `bw_est * rtt_min / mss`. On `CA_EVENT_LOSS`, it sets ssthresh the same way and requests RTT-min reset on the next ACK.

## Dependencies

The file depends on TCP congestion-control registration, Reno congestion avoidance and undo, ACK event callbacks, ACK sample delivery, inet diag Vegas-compatible info structures, jiffies conversion helpers, and TCP cwnd/MSS state.

## Integration Points

- Registered as congestion-control algorithm `"westwood"`.
- Uses `in_ack_event` for bandwidth accounting, which connects it directly to ACK processing beyond normal `cong_avoid`.
- Reuses `INET_DIAG_VEGASINFO` fields to report RTT and minimum RTT diagnostics.
- Uses Reno for regular cwnd probing and only overrides loss/CWR response through bandwidth-derived ssthresh.

## Risks

- Bandwidth estimates depend on ACK timing and can be distorted by ACK compression, delayed ACKs, or receiver behavior.
- `rtt_min` starts conservatively and is reset after loss; stale or noisy RTT minima affect post-loss cwnd.
- Slow-path duplicate ACK accounting is subtle; mistakes in `accounted`/`cumul_ack` can over- or under-estimate bandwidth.
- Division by `mss_cache` assumes a valid MSS; TCP core must initialize it before active use.

## Test/Build Signals

- Build should pass the private-state size guard.
- Runtime tests should validate bandwidth filtering over RTT windows, duplicate/delayed ACK accounting, CWR and loss ssthresh calculation, inet diag output, and selection by `"westwood"`.
- ACK-compression and delayed-ACK scenarios are important for regression tests.

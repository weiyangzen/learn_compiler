# Research: sources/linux/net/ipv4/tcp_vegas.c

## Purpose

`tcp_vegas.c` implements the TCP Vegas congestion-control module. Vegas estimates queueing by comparing current RTT against base RTT and adjusts cwnd once per RTT to keep the inferred number of queued packets between configurable `alpha` and `beta` bounds.

## Important APIs/Data Structures

- Module parameters `alpha`, `beta`, and `gamma` tune lower queue bound, upper queue bound, and slow-start exit threshold.
- `struct vegas` is defined in `tcp_vegas.h` and stored in `ICSK_CA_PRIV_SIZE`.
- Exported helpers are `tcp_vegas_init()`, `tcp_vegas_pkts_acked()`, `tcp_vegas_state()`, `tcp_vegas_cwnd_event()`, `tcp_vegas_cwnd_event_tx_start()`, and `tcp_vegas_get_info()`.
- `struct tcp_congestion_ops tcp_vegas` registers the `"vegas"` congestion-control algorithm.

## Control Flow

`tcp_vegas_init()` initializes `baseRTT` and enables a fresh sampling round. RTT sampling in `tcp_vegas_pkts_acked()` ignores invalid samples, adds one microsecond to avoid zero, updates the all-time base RTT, tracks the minimum RTT in the current RTT window, and increments `cntRTT`.

`tcp_vegas_cong_avoid()` falls back to Reno if Vegas sampling is disabled. Once ACKs pass `beg_snd_nxt`, it performs a once-per-RTT adjustment if more than two RTT samples were collected. It computes target cwnd from `cwnd * baseRTT / minRTT` and `diff` as inferred queue occupancy. In slow start, `diff > gamma` exits to congestion avoidance by setting cwnd near the target rate. In congestion avoidance, `diff > beta` decrements cwnd, `diff < alpha` increments cwnd, and in-range diff leaves cwnd unchanged. It clamps cwnd and resets per-RTT sampling.

State and cwnd-event hooks disable sampling outside `TCP_CA_Open` and restart sampling after idle or cwnd restart. `tcp_vegas_get_info()` exposes Vegas diagnostic data through inet diag.

## Dependencies

The file depends on TCP congestion-control registration, ACK sample delivery, Reno fallback helpers, cwnd/ssthresh helpers, inet diag `tcpvegas_info`, module parameters, and `tcp_vegas.h`.

## Integration Points

- Registered as a normal TCP congestion-control module named `"vegas"`.
- Exports Vegas helpers for algorithms that embed Vegas state, notably YeAH in this group.
- Exposes diagnostics with `INET_DIAG_VEGASINFO`.
- Uses TCP CA state transitions and cwnd events supplied by the core stack.

## Risks

- Vegas relies on RTT samples; delayed ACKs or too few ACKs force Reno fallback for that RTT.
- `baseRTT` is a long-lived minimum and can become stale after path changes.
- Incorrect private-state sizing would corrupt congestion-control private storage; module init uses `BUILD_BUG_ON`.
- It modifies cwnd based on queue delay, so it may yield bandwidth to loss-based flows.

## Test/Build Signals

- Build should verify `sizeof(struct vegas) <= ICSK_CA_PRIV_SIZE`.
- Module parameters should be visible and writable according to mode `0644`.
- Runtime tests should verify Reno fallback with too few samples, slow-start exit at `gamma`, cwnd increase/decrease around `alpha`/`beta`, state disable/enable, idle restart, and inet diag Vegas info.

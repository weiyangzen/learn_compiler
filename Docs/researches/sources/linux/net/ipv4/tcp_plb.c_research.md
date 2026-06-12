# Research: sources/linux/net/ipv4/tcp_plb.c

## Purpose

`tcp_plb.c` implements TCP Protective Load Balancing state updates. PLB watches transport congestion signals across RTT rounds and, after sustained congestion or idle periods, requests a transmit hash change so ECMP/WCMP fabrics can choose a different path. It also suppresses PLB after RTOs to avoid immediately returning traffic to a path that may have been black-holed.

## Important APIs/Data Structures

- `struct tcp_plb_state` is supplied by the caller and holds `consec_cong_rounds` and `pause_until`.
- `tcp_plb_update_state()` updates consecutive congested round accounting using `cong_ratio` and namespace sysctls.
- `tcp_plb_check_rehash()` decides whether to call `sk_rethink_txhash()` and increments `tp->plb_rehash`.
- `tcp_plb_update_state_upon_rto()` sets a randomized pause window after an RTO and clears congestion-round state.
- All three functions are exported with `EXPORT_SYMBOL_GPL()`.

## Control Flow

Once per RTT, TCP calls `tcp_plb_update_state()` with a congestion ratio. If PLB is disabled, it returns immediately. Otherwise, ratios below `sysctl_tcp_plb_cong_thresh` reset the consecutive-round counter, while ratios at or above the threshold increment it up to `sysctl_tcp_plb_rehash_rounds`.

`tcp_plb_check_rehash()` compares the accumulated rounds against forced and idle rehash thresholds. It also validates `pause_until`, handling `tcp_jiffies32` wrap by clearing stale or impossible pause ranges. If no RTO pause is active and a threshold is met, it calls `sk_rethink_txhash()`, resets the round counter, increments the per-socket `plb_rehash` counter, and records `LINUX_MIB_TCPPLBREHASH`.

On RTO, `tcp_plb_update_state_upon_rto()` computes a randomized pause of one to two times `sysctl_tcp_plb_suspend_rto_sec`, stores it in `pause_until`, and resets consecutive congestion rounds.

## Dependencies

The file depends on `<net/tcp.h>`, namespace IPv4 sysctls, `tcp_jiffies32`, random-number helpers, TCP socket state, `sk_rethink_txhash()`, and Linux network MIB counters.

## Integration Points

- Congestion-control or TCP core code supplies per-round congestion ratios and invokes PLB checks.
- Rehashing affects the socket transmit hash used by lower layers for flow distribution.
- RTO handling calls the RTO update helper so PLB does not fight timeout-driven path avoidance.
- Namespace sysctls provide runtime policy knobs for enablement, thresholds, rehash delay, idle behavior, and RTO suspension.

## Risks

- Incorrect wrap handling around `pause_until` could suppress PLB indefinitely or allow immediate rehash after an RTO.
- Overly aggressive thresholds can induce reordering by changing paths while packets are still outstanding; the idle rehash path tries to reduce this but depends on `packets_out`.
- PLB assumes transmit hash changes influence path selection; on devices or routes that ignore it, counters may rise without path changes.
- Callers must provide meaningful congestion ratios once per RTT; noisy or mis-timed signals can cause path churn.

## Test/Build Signals

- Compile coverage is simple because the file only includes TCP core APIs.
- Runtime validation can watch `LINUX_MIB_TCPPLBREHASH` and per-socket `plb_rehash`.
- Functional tests should vary PLB sysctls, drive congestion ratios above and below threshold, verify idle-only rehash behavior, and ensure RTO pauses block rehash until expiry.

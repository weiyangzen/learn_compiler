# Research: sources/linux/net/rxrpc/rtt.c

## Purpose
This file calculates RxRPC RTT, smoothed RTT, variance, retransmission timeout, minimum RTT, and timeout backoff. The implementation is adapted from TCP-style RFC6298/Jacobson estimators and feeds retransmission/RACK behavior.

## Important APIs and Data Structures
Important entry points are `rxrpc_call_add_rtt()`, `rxrpc_get_rto_backoff()`, and `rxrpc_call_init_rtt()`. Internal helpers include `rxrpc_rtt_estimator()`, `rxrpc_set_rto()`, `rxrpc_ack_update_rtt()`, `rxrpc_update_rtt_min()`, and clamp helpers for minimum/maximum RTO. State is stored on `struct rxrpc_call`: `srtt_us`, `mdev_us`, `mdev_max_us`, `rttvar_us`, `rto_us`, `backoff`, `rtt_count`, `rtt_taken`, and `min_rtt`.

## Control Flow
At call initialization, default RTO and deviation values are seeded. When ACK/response processing supplies a valid send/response timestamp pair, `rxrpc_call_add_rtt()` computes the sample, updates min RTT, runs the smoothed RTT estimator, recomputes bounded RTO, resets backoff, increments sample counters, writes recent SRTT/RTO to the peer, and traces the result. Retransmission code requests a backoff-adjusted timeout; if this is a retransmission and still below the max, the call backoff increases.

## Dependencies
The file depends on ktime math, minmax running-min helpers, call/peer state from `ar-internal.h`, and tracepoints. Send-side code records RTT probes, while ACK receive paths call into this file when probes complete.

## Integration Points
`output.c` starts RTT probes on ACK pings and request-ACK DATA packets. ACK processing updates the estimator through `rxrpc_call_add_rtt()`. Peer proc output and kernel peer APIs expose recent smoothed RTT. RACK/TLP and retransmission timers consume `rxrpc_get_rto_backoff()`.

## Risks
Negative or retransmission-tainted samples must be ignored to avoid corrupting RTO. Units are microseconds internally and nanoseconds for `ktime_t` return values. Backoff must reset only on valid RTT measurements. Bad estimator bounds can cause excessive retransmission or long stalls.

## Test and Build Signals
Signals include RTT trace events after ACK responses, peer `recent_srtt_us`/`recent_rto_us` updates in `/proc/net/rxrpc/peers`, retransmission timer growth after repeated loss, backoff reset after valid ACKs, and stable call setup defaults before samples are available.

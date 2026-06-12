# Research: sources/linux/net/sunrpc/timer.c

## Purpose
`timer.c` implements the SunRPC round-trip-time estimator used for datagram transports. It maintains smoothed RTT and deviation values per RPC timer class and computes retransmission timeout values.

## Important APIs/data structures
- `rpc_init_rtt(struct rpc_rtt *rt, unsigned long timeo)` initializes the estimator arrays.
- `rpc_update_rtt(struct rpc_rtt *rt, unsigned int timer, long m)` folds a measured RTT into smoothed RTT and deviation.
- `rpc_calc_rto(struct rpc_rtt *rt, unsigned int timer)` returns the current retransmission timeout.
- `struct rpc_rtt` contains `timeo`, five `srtt[]` entries, five `sdrtt[]` entries, and timeout counters.
- Constants: `RPC_RTO_MAX`, `RPC_RTO_INIT`, and `RPC_RTO_MIN`.

## Control flow
- Initialization sets `rt->timeo`, computes an initial smoothed RTT offset from the configured timeout, and initializes five timer buckets.
- Updates ignore timer index zero, negative measurements from jiffies wrap, and clamp zero measurements to one jiffy.
- `rpc_update_rtt()` applies Jacobson/Karels-style smoothing: it updates `srtt` by the RTT error, then updates `sdrtt` by the absolute error against the current deviation estimate, with a minimum variance floor.
- `rpc_calc_rto()` returns the fixed configured timeout for timer zero and otherwise returns approximately `A + 4D`, capped at `RPC_RTO_MAX`.

## Dependencies
- Kernel jiffy timing via `HZ`.
- `struct rpc_rtt` and RPC client timeout use from `linux/sunrpc/clnt.h`.
- Exported symbols are used by generic transport timeout code, especially `xprt_adjust_timeout()` and reply RTT update paths.

## Integration points
- Datagram transports and RPC clients call this estimator to adapt retransmission behavior for frequently issued NFS RPCs.
- The generic transport layer resets RTT state on major timeout to re-enter a slow-start-like timeout phase.
- Timer index values are selected by higher-level RPC/NFS operation metadata.

## Risks
- Timer index zero has special fixed-timeout semantics; callers passing an unexpected zero silently skip updates and use the conservative timeout.
- The estimator stores scaled values and casts unsigned array entries through `long *`; the code assumes compatible representation and alignment.
- Negative RTT samples are treated as jiffies wrap and ignored, so repeated clock anomalies can leave stale estimates.
- The implementation is tuned for datagram protocols and should not be assumed to describe stream transport behavior.

## Test/build signals
- Unit-style checks should initialize with several `timeo` values, update each nonzero timer bucket, verify minimum deviation clamping, and verify maximum RTO capping.
- Integration signals include changing datagram retransmission timeouts after successful replies and full RTT reset after a major timeout in `xprt_adjust_timeout()`.

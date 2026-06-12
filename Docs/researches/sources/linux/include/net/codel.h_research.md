# Research: sources/linux/include/net/codel.h

## Purpose
`codel.h` defines the shared types, timing helpers, parameters, variables, stats, and callback signatures for the CoDel active queue management algorithm.

## Important APIs/data structures
Important definitions are `codel_time_t`, `codel_tdiff_t`, `MS2TIME`, `codel_get_time`, wrap-safe time comparison macros, `codel_time_to_us`, `struct codel_params`, `struct codel_vars`, `struct codel_stats`, `CODEL_DISABLED_THRESHOLD`, and callback typedefs for skb length, time, drop, and dequeue operations.

## Control flow
This header supplies state containers and clock math. Queueing disciplines initialize params/vars/stats in implementation code, stamp enqueue time externally, and use callbacks to let the generic CoDel algorithm operate on qdisc-specific queues.

## Dependencies
It depends on Linux timekeeping, `ktime_get_ns`, `do_div`, type checking macros, sk_buffs, and integer wraparound arithmetic.

## Integration points
It is consumed by `codel_impl.h`, `codel_qdisc.h`, and qdisc implementations that embed CoDel state while supplying queue-specific skb operations.

## Risks
CoDel time uses shifted nanoseconds in a 32-bit serial-number space, so incorrect comparisons or unit conversions can break wrap safety. `mtu`, ECN, and CE threshold fields affect drop/mark behavior and must be initialized.

## Test/build signals
Compile coverage comes from qdisc implementations using CoDel. Runtime signals include qdisc latency/drop/ECN behavior and unit-like validation of wrap-safe time comparisons and `codel_time_to_us`.

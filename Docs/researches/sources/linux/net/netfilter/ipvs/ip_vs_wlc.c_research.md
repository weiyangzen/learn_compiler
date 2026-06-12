# Research: sources/linux/net/netfilter/ipvs/ip_vs_wlc.c

## Purpose

`ip_vs_wlc.c` implements the weighted least-connection scheduler named `wlc`. It selects the destination with the lowest connection overhead normalized by destination weight, allowing higher-capacity servers to receive proportionally more connections.

## Important APIs/Data Structures

- `ip_vs_wlc_schedule()` is the scheduler callback.
- `ip_vs_wlc_scheduler` registers scheduler name `wlc`.
- `ip_vs_dest_conn_overhead()` supplies the load numerator.
- Destination `weight` is read atomically and used as the denominator without floating-point arithmetic.

## Control Flow

The schedule path first finds the first destination that is not overloaded and has positive weight. It then continues through the service destination list and compares normalized load using cross multiplication: `old_overhead * candidate_weight > candidate_overhead * old_weight`. The selected destination is returned; if no eligible destination exists, `ip_vs_scheduler_err()` reports that no destination is available.

Initialization and cleanup register/unregister the scheduler, with `synchronize_rcu()` on exit.

## Dependencies

- `<net/ip_vs.h>` provides scheduler and destination primitives.
- The scheduler registry in `ip_vs_sched.c` owns module lookup and service binding.
- Uses kernel atomics and 64-bit casts to reduce overflow risk in weighted comparisons.

## Integration Points

- Services configured for `wlc` dispatch new connections through this callback.
- Destination weight, overload, active connection, and inactive connection updates from control and connection code directly affect choices.
- Debug output uses common IPVS address formatting and counter reporting.

## Risks

- The scan is linear for every scheduled connection.
- Weight changes race naturally with scheduling because weights are read atomically but no snapshot is taken; this is acceptable for approximate load balancing but can produce transient choices.
- Very large overhead and weight products rely on `__s64` headroom.

## Test/Build Signals

- Builds as the IPVS weighted least-connection scheduler module.
- Registration emits the common scheduler registration message.
- Useful tests compare selection under unequal weights and verify zero-weight or overloaded destinations are skipped.

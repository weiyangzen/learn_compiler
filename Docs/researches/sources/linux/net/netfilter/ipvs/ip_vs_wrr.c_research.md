# Research: sources/linux/net/netfilter/ipvs/ip_vs_wrr.c

## Purpose

`ip_vs_wrr.c` implements the weighted round-robin scheduler named `wrr`. It cycles through destinations with a current required weight so that higher-weight destinations are selected more frequently.

## Important APIs/Data Structures

- `struct ip_vs_wrr_mark` stores scheduler state: current destination cursor `cl`, current weight `cw`, maximum adjusted weight `mw`, and decrement interval `di`.
- `ip_vs_wrr_gcd_weight()` computes the greatest common divisor of positive weights.
- `ip_vs_wrr_max_weight()` finds the maximum destination weight.
- `ip_vs_wrr_init_svc()`, `ip_vs_wrr_done_svc()`, and `ip_vs_wrr_dest_changed()` manage per-service state.
- `ip_vs_wrr_schedule()` implements the weighted selection loop.

## Control Flow

Service initialization allocates an `ip_vs_wrr_mark`, initializes the cursor to the list head, computes `di` and adjusted `mw`, and starts `cw` at `mw`. Destination add, delete, or update resets the cursor and recomputes these values under `sched_lock`.

Scheduling scans from the current cursor looking for a non-overloaded destination whose weight is at least `cw`. If none is found, `cw` is reduced by `di`; after the last pass it wraps back to `mw`. The implementation intentionally makes the final pass use threshold 1 so destinations whose weight changed below the old GCD can still be selected.

## Dependencies

- Uses `<linux/gcd.h>` for weight normalization.
- Uses IPVS scheduler core, destination counters, flags, atomics, RCU list traversal, and `kfree_rcu()`.
- Relies on `svc->sched_lock` to serialize cursor and weight-threshold state changes.

## Integration Points

- The scheduler core calls service lifecycle hooks and the schedule callback through `struct ip_vs_scheduler`.
- Destination management paths trigger `add_dest`, `del_dest`, and `upd_dest` to rebuild WRR state.
- Module cleanup unregisters the scheduler and waits with `synchronize_rcu()`.

## Risks

- State corruption or unfairness can result if destination changes occur without the scheduler callback path.
- Weight changes are handled approximately in the presence of concurrent scheduling.
- The algorithm can traverse the list multiple times when many destinations are overloaded or below the current threshold.

## Test/Build Signals

- Builds as the `wrr` scheduler module and logs scheduler registration.
- Functional signals include destination selection ratios matching configured weights over many connections.
- Edge tests should include all weights zero, GCD changes, deleting the current cursor, and overloaded destinations.

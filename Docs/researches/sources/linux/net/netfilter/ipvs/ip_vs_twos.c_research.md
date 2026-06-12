# Research: sources/linux/net/netfilter/ipvs/ip_vs_twos.c

## Purpose

`ip_vs_twos.c` implements the power-of-two-choices scheduler named `twos`. It randomly samples two weighted destinations and chooses the one with lower normalized connection overhead.

## Important APIs/Data Structures

- `ip_vs_twos_schedule()` is the sole scheduler callback.
- `ip_vs_twos_scheduler` registers scheduler name `twos`.
- `get_random_u32_below()` generates weighted random thresholds.
- `ip_vs_dest_conn_overhead()` supplies the load metric for sampled destinations.

## Control Flow

The scheduler first totals all positive destination weights while skipping overloaded destinations. If no eligible destination exists, it reports no destination available. It then generates two random thresholds in the total weight range and scans the destinations again, selecting the destination where each threshold crosses zero. If both choices are found, it compares `overhead / weight` by cross multiplication and returns the lower-load choice.

## Dependencies

- Uses `<linux/random.h>` for random sampling.
- Uses IPVS scheduler, destination, debug, and registration APIs from `<net/ip_vs.h>`.
- Depends on RCU-safe traversal of service destinations.

## Integration Points

- Services configured with scheduler `twos` use this module for probabilistic load spreading.
- Destination weight affects sampling probability, while connection overhead affects final choice between the two samples.
- Cleanup uses `synchronize_rcu()` after unregistering the scheduler.

## Risks

- The random threshold code adds one to `total_weight`, making threshold zero possible and slightly affecting distribution.
- If the second random choice is not resolved, the function keeps the first choice.
- Per-decision cost is two linear scans, though no persistent scheduler state is needed.

## Test/Build Signals

- Builds as the `twos` scheduler module.
- Statistical tests should verify weighted sampling and lower-overhead choice behavior over many iterations.
- Edge tests should cover one destination, zero weights, overloaded destinations, and very large total weights.

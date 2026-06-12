# Research: sources/linux/include/linux/dim.h

## Purpose
This header defines Dynamic Interrupt Moderation support for networking and RDMA users. DIM samples traffic/completion rates and recommends interrupt moderation profiles that balance latency and throughput.

## Important APIs/Data Structures
`struct dim_cq_moder` carries moderation values: usecs, packets, completions, and CQ period mode. `struct dim_sample` and `struct dim_stats` hold sampled counters and calculated rates. `struct dim` is the per-queue state machine, including current profile, tuning state, work item, and previous stats. Public APIs include `net_dim()`, `rdma_dim()`, `dim_calc_stats()`, `net_dim_get_*_moderation()`, and netdev IRQ moderation setup helpers.

## Control Flow
Consumers periodically update samples with `dim_update_sample()` or `dim_update_sample_with_comps()` and call `net_dim()` or `rdma_dim()`. After enough events, DIM compares current stats with previous stats, moves left or right across profiles, parks on a local optimum, and schedules the consumer-provided work item to apply the new moderation.

## Dependencies
The header depends on kernel timekeeping, workqueues, RCU profile storage, and net device structures. RDMA users share the generic `struct dim` algorithm state but use RDMA-specific profile counts.

## Integration Points
Network drivers use `net_dim_init_irq_moder()` to attach Rx/Tx profiles and work callbacks to a `struct net_device`. Queue-specific code keeps a `struct dim` and applies the returned `struct dim_cq_moder` to hardware interrupt coalescing registers.

## Risks
Counter wrap-around, unreliable samples, and too-frequent calls can cause unstable moderation. Work cancellation must run before queue teardown. Drivers must respect which fields are supported by their hardware using the profile and coalescing flags.

## Test/Build Signals
Signals include successful builds for net and RDMA consumers, DIM profile application under traffic, stable behavior across counter wrap, and teardown tests using `net_dim_work_cancel()`.

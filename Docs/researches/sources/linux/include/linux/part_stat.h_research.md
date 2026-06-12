# Research: sources/linux/include/linux/part_stat.h

## Purpose
Defines per-CPU block-device partition statistics and helper macros for updating and reading disk I/O counters.

## Important APIs/Data Structures
`struct disk_stats` stores nanoseconds, sector counts, I/O counts, merge counts, I/O ticks, and local in-flight counters. `part_stat_lock()` and `part_stat_unlock()` disable and enable preemption around per-CPU updates. Macros read, add, subtract, increment, decrement, and accumulate stats, including propagation from partitions to whole devices. `bdev_count_inflight()` is declared for in-flight accounting.

## Control Flow
Writers disable preemption, update the current CPU's `bd_stats`, and if the target is a partition, mirror the update to the whole block device. Readers sum across all possible CPUs. Local in-flight helpers operate on `local_t` fields.

## Dependencies
Includes `linux/blkdev.h` and `asm/local.h`; relies on per-CPU APIs, CPU iteration, `struct block_device`, and block stat group constants.

## Integration Points
Block layer request accounting and `/proc` or sysfs statistic readers use these macros to maintain partition and disk-level counters with low write-side overhead.

## Risks
Update macros are expected to run between preemption-disable lock/unlock. Forgetting that can update the wrong per-CPU slot after migration. Whole-device propagation makes double accounting possible if callers update both partition and whole disk separately.

## Test/Build Signals
Build coverage requires block-device statistic users and partition helpers. Runtime signals include correct `/sys/block/*/stat` aggregation, in-flight counts, and no preemption warnings around updates.

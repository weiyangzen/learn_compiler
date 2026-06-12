# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_stats_types.h

## Purpose
Defines GT statistics counter identifiers and the per-CPU counter storage type.

## Important APIs/data structures
`enum xe_gt_stats_id` enumerates SVM page fault, TLB invalidation, migration/copy timing and size, hardware engine group queue, and PRL counters. `struct xe_gt_stats` holds a cacheline-aligned `u64 counters[]` array indexed by that enum.

## Control flow
The implementation increments counters by enum id and prints each by matching string table index.

## Dependencies
Depends on Linux integer types and cacheline alignment annotations.

## Integration points
Included by `xe_gt_stats.h` and any code that increments specific GT statistic IDs.

## Risks
Adding enum values requires updating the description table in `xe_gt_stats.c`; otherwise print output can be wrong or missing.

## Test/build signals
Compile-time array initializers in the implementation should catch many enum/table mismatches. Runtime output should include each counter exactly once.

# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_idle_types.h

## Purpose
`xe_gt_idle_types.h` defines the idle-state enum and per-GT idle accounting structure used by GT idle sysfs and power-management code.

## Important APIs and Data Structures
`enum xe_gt_idle_state` defines `GT_IDLE_C0`, `GT_IDLE_C6`, and `GT_IDLE_UNKNOWN`. `struct xe_gt_idle` stores a state name, power-gating enable bits, residency multiplier, accumulated and previous residency counters, a raw spinlock, and callback pointers for current idle state and raw residency counter.

## Control Flow
The implementation initializes callbacks based on render versus media GT, then sysfs reads use those callbacks under runtime PM and use the raw spinlock to safely update residency accounting.

## Dependencies
The type header depends on spinlock and integer types and forward-declares `struct xe_guc_pc`.

## Integration Points
Embedded in `struct xe_gt` and consumed by `xe_gt_idle.c`, GT sysfs, and debugfs power-gating diagnostics.

## Risks
Callback pointers must be initialized before reads. The raw spinlock protects counter extension but does not prevent missed multiple wraps if userspace reads too infrequently.

## Test and Build Signals
Build validates embedding and callback signatures. Runtime signals include stable idle-state strings and monotonic accumulated residency in sysfs.

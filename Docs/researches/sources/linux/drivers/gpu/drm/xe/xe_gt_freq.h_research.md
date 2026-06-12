# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_freq.h

## Purpose
`xe_gt_freq.h` declares the GT frequency sysfs initialization function.

## Important APIs and Data Structures
The single public API is `xe_gt_freq_init(struct xe_gt *gt)`, with `struct xe_gt` forward-declared.

## Control Flow
GT initialization calls this after the GT sysfs kobject exists and GuC PC state is initialized enough to back frequency attributes.

## Dependencies
The header has no direct includes, keeping it lightweight.

## Integration Points
`xe_gt.c` consumes this API during full GT initialization.

## Risks
Call ordering matters; calling before GT sysfs exists or before GuC PC setup would make implementation fail or expose broken attributes.

## Test and Build Signals
Compilation verifies the declaration. Runtime signal is successful creation of `freq0` sysfs attributes.

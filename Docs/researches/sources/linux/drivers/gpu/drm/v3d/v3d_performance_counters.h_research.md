# Research: sources/linux/drivers/gpu/drm/v3d/v3d_performance_counters.h

## Purpose
Defines shared V3D performance-counter descriptor and generation information structures.

## Important APIs and Data Structures
`struct v3d_perf_counter_desc` holds a counter name and category. `struct v3d_perfmon_info` records the maximum counter count and descriptor table pointer.

## Control Flow
No executable flow is present; `v3d_perfmon.c` fills descriptor arrays and exposes them through these structures.

## Dependencies
Uses standard C types through includers and has an include guard.

## Integration Points
Included by `v3d_drv.h`, which makes performance monitor types available across the V3D driver.

## Risks
Descriptor schema changes affect IOCTL responses and debug/user expectations. Counter count must match the actual descriptor table size.

## Test and Build Signals
Build success validates structure visibility. Runtime signals include correct counter metadata returned by perfmon query IOCTLs.

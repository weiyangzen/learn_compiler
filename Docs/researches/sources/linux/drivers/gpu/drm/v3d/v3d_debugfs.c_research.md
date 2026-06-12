# Research: sources/linux/drivers/gpu/drm/v3d/v3d_debugfs.c

## Purpose
Provides V3D debugfs views for registers, hardware identity, BO statistics, measured clock rate, and MMU state.

## Important APIs and Data Structures
Defines register descriptor tables for hub, GCA, core, and CSD registers, plus debugfs show functions for `regs`, `ident`, `bo_stats`, `measure_clock`, and `mm`. `v3d_debugfs_init()` registers the debugfs info list.

## Control Flow
Each show function obtains the DRM/V3D device from the debugfs context, reads relevant MMIO registers or driver counters, formats them into a seq file, and skips generation-inapplicable registers through descriptor version bounds.

## Dependencies
Depends on Linux debugfs/seq/circ/string helpers, DRM debugfs/print APIs, and V3D register and device definitions.

## Integration Points
Registered through the DRM driver debugfs hook in `v3d_drv.c`. Uses register macros from `v3d_regs.h` and state from `v3d_drv.h`.

## Risks
Reading registers while hardware is suspended or reset can produce invalid values. Version gating must match register availability. Clock measurement has timing sensitivity.

## Test and Build Signals
Signals include presence of debugfs files, readable output on supported hardware, no faults during suspend/remove races, and sane register/BO/MMU values.

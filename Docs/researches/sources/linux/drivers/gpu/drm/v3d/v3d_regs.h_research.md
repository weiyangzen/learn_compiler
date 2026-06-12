# Research: sources/linux/drivers/gpu/drm/v3d/v3d_regs.h

## Purpose
Defines V3D register offsets, bit masks, and field helper macros for hub, core, TFU, MMU, CSD, performance counter, GMP, error, bridge, and SMS blocks.

## Important APIs and Data Structures
Key macros include `V3D_MASK`, `V3D_SET_FIELD`, `V3D_SET_FIELD_VER`, and `V3D_GET_FIELD`, plus hundreds of register offset and bitfield definitions. Several macros are generation-aware, especially for V3D 7.1 register layout changes.

## Control Flow
No runtime flow is present. C files use these constants with MMIO access macros from `v3d_drv.h` to program and inspect hardware.

## Dependencies
Depends on Linux bit operations. Register users depend on valid mapped MMIO bases and correct hardware generation detection.

## Integration Points
Included by V3D driver, debugfs, GEM/reset/cache, IRQ, MMU, and perfmon code. It is the hardware contract for the whole V3D subset.

## Risks
Incorrect offsets or masks cause silent hardware misprogramming. Version-conditioned register macros must match hardware generations used by `v3d_dev->ver`. Broad use means changes have large blast radius.

## Test and Build Signals
Build signals catch missing macro names. Runtime signals include successful probe identity reads, job submission, IRQ handling, MMU setup, debugfs register dumps, and perfmon operation across supported generations.

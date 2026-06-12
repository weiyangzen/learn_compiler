# Research: sources/linux/arch/xtensa/kernel/mxhead.S

## Purpose
- Provides the separate secondary-reset-vector startup path for Xtensa SMP systems that need a distinct reset section for non-boot CPUs.

## Important APIs/Data Structures
- Exported symbol `_SecondaryResetVector` in `.SecondaryResetVector.text`.

## Control Flow
- The code mirrors the early boot sequence from `head.S`: initialize window/debug PS state, optionally initialize the MMU, zero the boot-parameter pointer, and jump into `_startup`.

## Dependencies
- Depends on the same MMU/cache setup helpers and register definitions as primary boot, plus the `CONFIG_SECONDARY_RESET_VECTOR` build path.

## Integration Points
- Referenced by hardware or platform code that boots secondary CPUs through a dedicated reset vector instead of the main entry point.

## Risks
- This path must stay behaviorally aligned with the primary boot prologue. Divergence creates secondary-only startup failures that are hard to diagnose.

## Test/Build Signals
- Build signal is successful assembly when the secondary reset vector feature is enabled.
- Runtime signals are reliable secondary CPU startup via the alternate reset section.

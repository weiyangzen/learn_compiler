# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_regs.h

## Purpose
This header centralizes GT MMIO register definitions and bit fields used by the listed GT code and adjacent GT subsystems.

## Important APIs/data structures
It defines `_MMIO`, `MCR_REG`, and `PERF_REG`-based register constants for clock/RPM config, MCR selectors and semaphores, render/context/chicken/workaround registers, ring fault and fault data registers, PAT/MOCS/GAM registers, CCS mode, PM/RPS/RC6 registers, forcewake registers, Gen11+ interrupt banks/masks/identity registers, and standalone media GSI base offsets.

## Control flow
There is no executable flow. The register macros feed uncore read/write paths, MCR steering logic, IRQ programming, PM/debugfs/sysfs reporting, clock derivation, fault clearing, and CCS mode programming.

## Dependencies
It includes `i915_reg_defs.h`, which provides MMIO register wrapper types and bitfield helpers.

## Integration points
All major listed implementation files include this header directly or indirectly. `intel_gt_mcr.c` relies on MCR selector/semaphore fields and MCR register annotations; IRQ code uses Gen11 bank/mask/identity definitions; PM/sysfs/debugfs use RC6/RPS/perf-limit definitions.

## Risks
Register offsets and bit masks are hardware contracts. Incorrect definitions can cause writes to wrong hardware blocks, lost interrupts, bad power state reporting, broken MCR steering, or invalid workaround programming. Some comments note intentional simplifications, such as `PERF_REG()` treating technically multicast perf registers as ordinary offsets for heterogeneous lists.

## Test/build signals
Build coverage catches missing names but not wrong numeric values. Runtime signals include successful hardware init, correct IRQ routing, valid debugfs/sysfs readings, no MCR steering failures, and stable PM/fault handling across supported platforms.

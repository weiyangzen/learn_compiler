# Research: sources/linux/include/drm/intel/intel_gmd_misc_regs.h

## Purpose
Defines miscellaneous Intel graphics/display MMIO registers not specific to one higher-level subsystem.

## Important APIs/Data Structures
Important constants include `DISP_ARB_CTL` with FBC wake, tile swizzling, and FBC watermark-disable bits, plus `INSTPM` bits for self enable, AGP busy interrupt enable, force ordering, TLB invalidate, and sync flush.

## Control Flow
Callers read or update these registers during display arbitration, FBC setup, ordering control, or TLB/cache maintenance. The header contributes offsets and masks only.

## Dependencies
Depends on `_MMIO` and bit macros from Intel register helper headers.

## Integration Points
Integrates low-level display and GT setup paths with shared register names used across generations.

## Risks
These are direct hardware bits; read-modify-write discipline and platform checks are needed because not every bit is meaningful on every generation.

## Test/Build Signals
Build signals are macro expansion correctness. Runtime signals include expected FBC/arbitration behavior and successful TLB invalidate or sync flush programming.

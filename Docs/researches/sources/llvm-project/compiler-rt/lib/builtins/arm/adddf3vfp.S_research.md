# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/adddf3vfp.S

## Purpose
Implements VFP double addition for ARM targets using Darwin-style GPR argument passing when needed.

## Important APIs/Data Structures
Exports `__adddf3vfp`; uses `VMOV_TO_DOUBLE` and `VMOV_FROM_DOUBLE` helpers for soft calling convention.

## Control Flow
Hard-float targets perform `vadd.f64 d0, d0, d1`; other targets move GPR pairs to VFP registers, add, move result back, and return.

## Dependencies
Includes `../assembly.h`; requires VFP instruction support.

## Integration Points
ARM VFP helper listed by compiler-rt for compatibility with Darwin and libgcc-style builtin names.

## Risks
Calling convention mismatch would return corrupted values despite correct arithmetic.

## Test/Build Signals
Verify both `COMPILER_RT_ARMHF_TARGET` and non-hard-float assembly paths.

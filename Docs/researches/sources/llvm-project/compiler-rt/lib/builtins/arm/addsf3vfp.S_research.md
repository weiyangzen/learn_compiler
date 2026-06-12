# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/addsf3vfp.S

## Purpose
Implements VFP single-precision addition helper.

## Important APIs/Data Structures
Exports `__addsf3vfp`; uses `s0/s1` for hard-float and `s14/s15` with GPR moves otherwise.

## Control Flow
Moves operands into VFP registers if necessary, executes `vadd.f32`, moves the result back for non-hard-float ABI, and returns.

## Dependencies
Includes `../assembly.h`; requires VFP.

## Integration Points
Provides a target-specific fast arithmetic helper for ARM VFP environments.

## Risks
Register selection and ABI marshaling are more important than arithmetic logic here.

## Test/Build Signals
Build and run under hard-float and softfp-style conventions.

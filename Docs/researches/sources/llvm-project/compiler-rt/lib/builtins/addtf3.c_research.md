# Research: sources/llvm-project/compiler-rt/lib/builtins/addtf3.c

## Purpose
Implements quad-precision software floating-point addition through the generic floating-point add template when the target has `tf` mode.

## Important APIs/Data Structures
Defines `QUAD_PRECISION`, includes `fp_lib.h`, and under `CRT_HAS_TF_MODE` includes `fp_add_impl.inc`. Exports `COMPILER_RT_ABI fp_t __addtf3(fp_t a, fp_t b)`, where `fp_t` is configured by the quad-precision support header.

## Control Flow
The exported function delegates to `__addXf3__`. If `CRT_HAS_TF_MODE` is not available, the symbol body is not compiled, avoiding unsupported long-double/quad mode assumptions.

## Dependencies
Depends on `fp_lib.h` for quad precision type selection and on `fp_add_impl.inc` for the arithmetic algorithm.

## Integration Points
Integrated through compiler lowering of `__float128`/quad addition helpers and libgcc-compatible symbol resolution.

## Risks
The risk is target configuration mismatch: building this without real `tf` support would expose an invalid ABI. Functional risk is concentrated in shared IEEE-754 addition behavior for quad edge cases.

## Test/Build Signals
Build signals are `CRT_HAS_TF_MODE` and successful inclusion of the shared fp template. Tests should include quad NaN, infinity, signed zero, subnormal, and rounding cases.

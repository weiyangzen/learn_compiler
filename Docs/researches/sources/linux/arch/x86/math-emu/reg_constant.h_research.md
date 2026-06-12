# Research: sources/linux/arch/x86/math-emu/reg_constant.h

## Purpose
Declares the shared constant `FPU_REG` objects that other math-emulator source files use for arithmetic identities, special values, and transcendental reductions.

## Important APIs/Data Structures
- Exposes `extern FPU_REG const` declarations for `CONST_1`, `CONST_PI`, `CONST_PI2`, `CONST_PI2extra`, `CONST_PI4`, `CONST_Z`, `CONST_PINF`, `CONST_INF`, `CONST_MINF`, and `CONST_QNaN`.
- Includes `fpu_emu.h` so consumers see the `FPU_REG` type.

## Control Flow
- This is a pure interface header; it contributes no runtime control flow.
- Its practical role is to centralize symbol visibility for constant definitions shared across the arithmetic, load/store, and polynomial files.

## Dependencies
- Depends on the `FPU_REG` definition from `fpu_emu.h`.
- Is included by multiple `math-emu` C files, including arithmetic and transcendental implementations.

## Integration Points
- Acts as the contract between `reg_constant.c` and its consumers.
- `poly_*` code uses these constants for `pi`-based transforms, while other arithmetic code uses zero, infinity, and NaN constants for special-case propagation.

## Risks
- Header/implementation drift is possible because this header declares symbols like `CONST_PINF` and `CONST_MINF` that are not defined in the listed implementation file set.
- Any layout or type change in `FPU_REG` propagates directly into all consumers of these constants.

## Test/Build Signals
- Build-time linkage is the main signal: mismatched declarations or missing definitions will fail at compile or link time.
- There are no standalone tests attached to the header itself.

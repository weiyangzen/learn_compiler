# Research: sources/llvm-project/libc/src/__support/FPUtil/riscv/sqrt.h

## Purpose
Provides RISC-V hardware square-root specializations for `fputil::sqrt<float>` and `fputil::sqrt<double>` when the relevant FPU features are present.

## Important APIs/Data Structures
The file specializes `sqrt<float>` using `fsqrt.s` and `sqrt<double>` using `fsqrt.d`. It includes the generic sqrt declaration and relies on RISC-V architecture and CPU feature macros.

## Control Flow
The header rejects non-RISC-V inclusion. Conditional compilation emits the float specialization under `LIBC_TARGET_CPU_HAS_FPU_FLOAT` and the double specialization under `LIBC_TARGET_CPU_HAS_FPU_DOUBLE`; otherwise generic sqrt remains available.

## Dependencies
It depends on common/config macros, architecture and CPU feature properties, inline assembly support, and `generic/sqrt.h`.

## Integration Points
`FPUtil/sqrt.h` includes this file when builtin square root is unavailable and the target is RISC-V. It replaces the generic algorithm with hardware instructions for supported precisions.

## Risks
Inline assembly constraints use FPU registers and require matching compiler/target feature settings. Long double is not specialized here. Hardware exception and rounding behavior is delegated to the RISC-V FPU.

## Test/Build Signals
Builds should cover RISC-V float-only, double, and no-FPU configurations. Tests should compare hardware and generic results for normal values, subnormals, NaNs, infinities, signed zeros, negative inputs, and all supported rounding modes.

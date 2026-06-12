# Research: sources/llvm-project/libc/src/__support/FPUtil/sqrt.h

## Purpose
Acts as the top-level sqrt selection header, always importing the generic implementation and optionally specializing it with compiler builtins or target assembly.

## Important APIs/Data Structures
The visible API is the `fputil::sqrt` template declared by `generic/sqrt.h`, with specializations for float, double, and sometimes long double. Selection is controlled by `LIBC_USE_CONSTEXPR`, FPU feature macros, `__builtin_elementwise_sqrt`, and target architecture macros.

## Control Flow
The header first includes generic sqrt. If not in constexpr mode and FPU support exists, it prefers `__builtin_elementwise_sqrt`; otherwise it includes x86_64, AArch64, ARM, or RISC-V assembly specialization headers.

## Dependencies
It depends on architecture and CPU feature property macros and `generic/sqrt.h`; target-specific paths add their own dependencies.

## Integration Points
Libc math functions include this file when they want the configured sqrt implementation. It centralizes dispatch between portable correctness and target instruction acceleration.

## Risks
Macro combinations determine which specialization is visible, so incorrect target feature detection can cause invalid includes or missed optimizations. Builtin behavior must match fenv and rounding expectations. Constexpr builds intentionally remain generic.

## Test/Build Signals
Build signals are primarily target matrix coverage: generic constexpr, builtin path, x86 SSE2/x87, AArch64, ARM, and RISC-V. Runtime tests should validate special values and rounding parity across generic and specialized paths.

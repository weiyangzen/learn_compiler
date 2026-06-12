# Research: sources/linux/lib/zstd/common/cpu.h

## Purpose
`cpu.h` provides x86 CPUID probing and generated feature-test helpers for Zstd dynamic CPU dispatch.

## Important APIs/Data Structures
- `ZSTD_cpuid_t` stores CPUID feature registers `f1c`, `f1d`, `f7b`, and `f7c`.
- `ZSTD_cpuid()` executes CPUID where supported and returns zeroed feature bits elsewhere.
- Macro-generated helpers such as `ZSTD_cpuid_bmi1()`, `ZSTD_cpuid_bmi2()`, `ZSTD_cpuid_sse42()`, and many others test individual feature bits.

## Control Flow
On x86, `ZSTD_cpuid()` first queries leaf 0 for the maximum supported leaf, then conditionally reads leaves 1 and 7. The 32-bit PIC GCC path preserves `ebx` manually. Non-x86 builds leave all feature registers zero. Generated helpers return whether a bit is set in the stored CPUID struct.

## Dependencies
It includes `mem.h` for `U32` and static inline macro definitions.

## Integration Points
Zstd code that supports runtime dispatch can call `ZSTD_cpuid()` once and branch to BMI2 or other optimized implementations. `entropy_common.c` has BMI2 variants behind `DYNAMIC_BMI2` and accepts flags that can be driven by these helpers.

## Risks
Inline assembly constraints must preserve registers correctly, especially `ebx` under 32-bit PIC. CPUID only indicates hardware support; callers must also respect OS support for wider SIMD states where relevant. On non-x86, all feature tests are false.

## Test/Build Signals
Build on x86_64, i386 PIC, and non-x86 targets. Runtime tests should compare detected BMI feature bits against known CPU capabilities and ensure fallback paths run when bits are absent.

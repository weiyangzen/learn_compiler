# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/divsf3.S

## Purpose
Implements IEEE-754 single-precision soft-float division for ARM runtime builtins.

## Important APIs/Data Structures
Exports/aliases `__aeabi_fdiv`, `__divsf3`. Helper calls observed in this file are `__aeabi_fdiv`, `__compiler_rt_fnorm2`, `__compiler_rt_funder`; notable local labels include `div`, `divbyzero`, `inf_NaN`, `infret`, `invalid`, `overflow`, `tab`, `uncommon`.

## Control Flow
The common path extracts exponents and signs, normalizes mantissas, estimates the reciprocal from a table, refines it with Newton-Raphson, performs long-division quotient extraction, then rounds to nearest-even. Uncommon paths handle zero, denormal, infinity, and NaN cases.

## Dependencies
Includes `../assembly.h`. It depends on `assembly.h` and on listed C helpers for NaN propagation, denormal normalization, and underflow repair where helper calls are present.

## Integration Points
The file provides compiler-rt and AEABI builtin names used when hardware FP is unavailable or when the selected ABI requires a soft-float implementation.

## Risks
Risks are concentrated in IEEE edge cases: signaling NaN quieting and priority, denormal normalization, signed zero, infinity arithmetic, rounding ties to even, and preserving ABI register conventions across ARM/Thumb variants.

## Test/Build Signals
Build signals are successful ARM/Thumb assembly and expected symbol aliases. Runtime tests should include randomized comparisons against hardware or high-precision references plus targeted NaN, infinity, zero, denormal, overflow, and underflow cases.

## Source Notes
This report is based on the listed file only. The file has 619 source lines. Exported or macro-level symbols detected here: `__aeabi_fdiv`, `__divsf3`. Includes detected here: `../assembly.h`.

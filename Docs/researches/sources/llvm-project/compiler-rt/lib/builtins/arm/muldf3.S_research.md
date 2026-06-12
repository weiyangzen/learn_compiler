# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/muldf3.S

## Purpose
Implements IEEE-754 double-precision soft-float multiplication for ARM runtime builtins.

## Important APIs/Data Structures
Exports/aliases `__aeabi_dmul`, `__muldf3`. Helper calls observed in this file are `__aeabi_dmul`, `__compiler_rt_dnorm2`, `__compiler_rt_dunder`; notable local labels include `mul`, `naninf`, `overflow`, `retinf`, `retnan`, `retzero`, `rounded`, `shift11`, `shifted`, `uncommon`.

## Control Flow
The common path extracts sign/exponent/mantissa fields, multiplies normalized mantissas, normalizes and rounds the product, and packages the IEEE result. Uncommon paths branch out for zero, denormal, infinity, NaN, overflow, and underflow handling.

## Dependencies
Includes `../assembly.h`, `crt_endian.h`. It depends on `assembly.h` and on listed C helpers for NaN propagation, denormal normalization, and underflow repair where helper calls are present.

## Integration Points
The file provides compiler-rt and AEABI builtin names used when hardware FP is unavailable or when the selected ABI requires a soft-float implementation.

## Risks
Risks are concentrated in IEEE edge cases: signaling NaN quieting and priority, denormal normalization, signed zero, infinity arithmetic, rounding ties to even, and preserving ABI register conventions across ARM/Thumb variants.

## Test/Build Signals
Build signals are successful ARM/Thumb assembly and expected symbol aliases. Runtime tests should include randomized comparisons against hardware or high-precision references plus targeted NaN, infinity, zero, denormal, overflow, and underflow cases.

## Source Notes
This report is based on the listed file only. The file has 405 source lines. Exported or macro-level symbols detected here: `__aeabi_dmul`, `__muldf3`. Includes detected here: `../assembly.h`, `crt_endian.h`.

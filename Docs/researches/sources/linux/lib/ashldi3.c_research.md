# Research: sources/linux/lib/ashldi3.c

## Purpose
`ashldi3.c` supplies the generic libgcc-compatible 64-bit arithmetic left-shift helper `__ashldi3()` for architectures or compiler configurations that need a runtime helper for shifting `long long` values.

## Important APIs/Data Structures
- `long long notrace __ashldi3(long long u, word_type b)` performs `u << b` using two 32-bit halves.
- `DWunion` and `word_type` come from `<linux/libgcc.h>` and provide the split high/low representation.
- `EXPORT_SYMBOL(__ashldi3)` makes the helper available to linked kernel code/modules when built.
- `notrace` prevents tracing instrumentation on this low-level compiler helper.

## Control Flow
If the shift count is zero, the input is returned unchanged. Otherwise the code computes `bm = 32 - b`. For shifts of 32 bits or more, it zeros the low half and shifts the original low half into the high half. For smaller shifts, it shifts the low half left, carries high bits from the low half into the high half, and shifts the original high half left.

## Dependencies
- Includes `<linux/export.h>` and `<linux/libgcc.h>`.
- Built from `sources/linux/lib/Makefile` when `CONFIG_GENERIC_LIB_ASHLDI3` is selected.
- Relies on the calling compiler/runtime to invoke `__ashldi3` only for valid shift counts in the expected ABI range.

## Integration Points
- Provides a fallback compiler runtime routine for architectures without their own implementation.
- Link failures for missing `__ashldi3` are resolved by selecting `GENERIC_LIB_ASHLDI3` in architecture Kconfig.
- `notrace` and minimal dependencies make it suitable for very low-level call sites.

## Risks
- This helper implements compiler-runtime semantics, so changing signedness, half ordering, or symbol name would break ABI expectations.
- Shift counts outside expected ranges are not explicitly validated; callers rely on compiler-generated valid inputs.
- Instrumenting or tracing this helper could cause recursion or unexpected low-level dependencies.

## Test/Build Signals
- Build signal: selecting `CONFIG_GENERIC_LIB_ASHLDI3` compiles and links `ashldi3.o`.
- Functional signal: compiled 64-bit left shifts on 32-bit targets produce correct results for counts 0, 1, 31, 32, and 63.
- Link signal: no unresolved `__ashldi3` remains in configurations that need generic helper routines.


# Research: sources/linux/lib/ashrdi3.c

## Purpose
`ashrdi3.c` supplies the generic libgcc-compatible 64-bit arithmetic right-shift helper `__ashrdi3()` for architectures or compiler configurations that need a runtime helper for signed `long long` right shifts.

## Important APIs/Data Structures
- `long long notrace __ashrdi3(long long u, word_type b)` performs arithmetic right shift using high/low 32-bit halves.
- `DWunion` and `word_type` come from `<linux/libgcc.h>`.
- `EXPORT_SYMBOL(__ashrdi3)` exposes the helper when built.
- `notrace` prevents function tracing on a compiler runtime primitive.

## Control Flow
If the shift count is zero, the input is returned unchanged. The code computes `bm = 32 - b`. For shifts of 32 bits or more, it sign-fills the high half from the original sign bit and shifts the original high half into the low half. For smaller shifts, it shifts the high half arithmetically right, carries low bits from the high half into the low half, and shifts the original low half logically right.

## Dependencies
- Includes `<linux/export.h>` and `<linux/libgcc.h>`.
- Built by the lib Makefile when `CONFIG_GENERIC_LIB_ASHRDI3` is enabled.
- Assumes the compiler uses the expected helper ABI for signed 64-bit right shifts.

## Integration Points
- Used as a generic fallback for architectures that select `GENERIC_LIB_ASHRDI3`.
- Complements the other generic libgcc helper routines in `sources/linux/lib`.
- The exported symbol can satisfy module references if compiler-generated helper calls appear in modular code.

## Risks
- Arithmetic right shift must preserve sign; replacing signed high-half operations with unsigned logic would break negative values.
- Shift counts are not range-checked; the helper relies on compiler-generated valid calls.
- Low-level helper instrumentation could create recursion or tracing problems, hence `notrace` is important.

## Test/Build Signals
- Build signal: selecting `CONFIG_GENERIC_LIB_ASHRDI3` compiles and links `ashrdi3.o`.
- Functional signal: signed 64-bit right shifts match compiler expectations for positive and negative inputs with counts 0, 1, 31, 32, and 63.
- Link signal: no unresolved `__ashrdi3` remains in affected architecture builds.


# Research: sources/linux/include/linux/bits.h

## Purpose
`bits.h` defines foundational bit-mask construction macros and bit-width constants used throughout kernel headers. It extends UAPI and vDSO bit definitions with kernel-only type-checked helpers for fixed-width masks and bit values.

## Important APIs/Data Structures
- Word indexing: `BIT_MASK()`, `BIT_WORD()`, `BIT_ULL_MASK()`, `BIT_ULL_WORD()`.
- Width constants: `BITS_PER_BYTE` and `BITS_PER_TYPE(type)`.
- Mask builders: `GENMASK()`, `GENMASK_ULL()`, `GENMASK_U8()`, `GENMASK_U16()`, `GENMASK_U32()`, `GENMASK_U64()`, `GENMASK_U128()`.
- Fixed-width bit builders: `BIT_U8()`, `BIT_U16()`, `BIT_U32()`, and `BIT_U64()`.
- Validation macros: `GENMASK_INPUT_CHECK()`, `GENMASK_TYPE()`, `BIT_INPUT_CHECK()`, and `BIT_TYPE()`.

## Control Flow
For C compilation, the header includes build-bug and overflow helpers, then defines mask builders that combine compile-time order checks with type bounds. For assembly inclusion, it exposes only the long and unsigned-long-long mask builders via the lower-level UAPI/vDSO macros because `sizeof()` and build-bug expressions are not available.

## Dependencies
It includes `<vdso/bits.h>` and `<uapi/linux/bits.h>` first, then uses `linux/build_bug.h`, `linux/compiler.h`, and `linux/overflow.h` for C-only validation. It depends on `UL()`, `ULL()`, `BIT_ULL()`, `type_max()`, and compile-time constant detection.

## Integration Points
This header is a base dependency for `bitops.h` and any code constructing feature masks, register masks, queue flags, request flags, or packed field masks. The fixed-width helpers help drivers define masks that match hardware register widths.

## Risks
Incorrect high/low bit ordering is caught only when the expression is constant enough for compile-time checks. Shifts outside the type width intentionally trigger compiler diagnostics, so unusual nonconstant arguments can defer mistakes until runtime behavior. Assembly consumers do not get the same typed validation.

## Test/Build Signals
Build signals include compiler warnings or build-bug failures for invalid mask definitions. Coverage should include 32-bit and 64-bit builds because `GENMASK()` uses `unsigned long` width, while fixed-width macros should behave consistently across architectures.

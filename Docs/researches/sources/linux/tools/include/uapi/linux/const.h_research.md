# Research: sources/linux/tools/include/uapi/linux/const.h

## Purpose

`const.h` provides UAPI macros for writing constants that can be shared between C and assembler. It centralizes suffixing, casting, bit construction, alignment, and division-round-up helpers without forcing assembler-incompatible syntax.

## Important APIs and Data Structures

There are no structs. Important macros are `_AC()`, `_AT()`, `_UL()`, `_ULL()`, `_BITUL()`, `_BITULL()`, `_BIT128()`, `__ALIGN_KERNEL()`, `__ALIGN_KERNEL_MASK()`, and `__KERNEL_DIV_ROUND_UP()`. `_BIT128()` is available only outside assembler.

## Control Flow

Preprocessor flow differs for `__ASSEMBLY__`. In assembler, `_AC` and `_AT` leave constants unannotated. In C, `_AC` appends suffixes through token pasting and `_AT` casts the expression.

## Dependencies

The file is self-contained. It relies on compiler support for token pasting, `__typeof__`, and, for `_BIT128()`, `unsigned __int128` in C contexts.

## Integration Points

Many UAPI and kernel headers use these helpers to define bit masks and aligned values that must compile in both assembly and C. `kvm.h` includes this header for constants such as architecture-specific flags and size encodings.

## Risks

Using `_BIT128()` in assembler is intentionally unsupported. Alignment helpers evaluate their arguments in macro form, so callers should avoid side effects. Constant width matters: choosing `_UL` versus `_ULL` can affect shifts on 32-bit builds.

## Test and Build Signals

Signals are successful C and assembly preprocessing, correct values for 32-bit and 64-bit targets, and compile-time checks for alignment and bit masks generated through these macros.

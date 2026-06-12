# Research: sources/linux/tools/include/nolibc/stdint.h

## Purpose

`stdint.h` defines nolibc's fixed-width, least-width, fast-width, pointer-width, and max-width integer types and limits.

## Important APIs and Data Structures

Important typedefs include `uint8_t`, `int8_t`, `uint16_t`, `int16_t`, `uint32_t`, `int32_t`, `uint64_t`, `int64_t`, `size_t`, `ssize_t`, `uintptr_t`, `intptr_t`, `ptrdiff_t`, `intmax_t`, and `uintmax_t`. Important macros include the `INT*_MIN`, `INT*_MAX`, `UINT*_MAX`, `SIZE_MAX`, pointer limits, and fast/least-width limits.

## Control Flow

There is no runtime flow. Type and limit definitions are selected from compiler predefined size and integer macros.

## Dependencies

The header is self-contained and depends on compiler-provided macros such as `__SIZE_TYPE__`, `__INTMAX_TYPE__`, `__UINTMAX_TYPE__`, `__LONG_MAX__`, and `__INT_MAX__`.

## Integration Points

Nearly every nolibc header depends on these typedefs, either directly or through `std.h`, `types.h`, and `stddef.h`.

## Risks

The assumptions that `int` is 32 bits, `long` is pointer-sized, and `long long` is 64 bits must hold for supported architectures. Adding unusual targets may require revisiting these definitions.

## Test and Build Signals

Signals include compile-time size assertions, builds across 32-bit and 64-bit targets, and tests that public structures match Linux UAPI layout.

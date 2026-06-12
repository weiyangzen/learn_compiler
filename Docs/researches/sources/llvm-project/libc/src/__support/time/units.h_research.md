# Research: sources/llvm-project/libc/src/__support/time/units.h

## Purpose
Provides constexpr user-defined literals for converting seconds, milliseconds, and microseconds between time units.

## Important APIs/Data Structures
Defines `_s_ns`, `_s_us`, `_s_ms`, `_ms_ns`, `_ms_us`, and `_us_ns` returning `time_t`.

## Control Flow
Each literal performs a compile-time multiplication by the appropriate decimal factor.

## Dependencies
Depends on `time_t`, common support, and config macros.

## Integration Points
Used by timeout validation, clock conversion, Darwin futex timeout conversion, Windows clock conversion, and GPU timing code.

## Risks
The literals return `time_t`, so very large literal values can overflow silently at compile time or runtime constant evaluation depending on the type width.

## Test/Build Signals
Compile-time static assertions should verify conversion factors. ABI tests on 32-bit `time_t` should consider overflow boundaries.

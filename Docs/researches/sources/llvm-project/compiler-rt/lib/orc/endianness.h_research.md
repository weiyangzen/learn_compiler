# Research: sources/llvm-project/compiler-rt/lib/orc/endianness.h

## Purpose

`endianness.h` provides byte-order utilities for ORC runtime serialization and low-level data handling. It detects host endianness and offers generic byte-swap functions for integral and enum types.

## Important APIs and Data Structures

Important APIs are `ByteSwap_16`, `ByteSwap_32`, `ByteSwap_64`, `IsBigEndianHost`, `IsLittleEndianHost`, overloaded `getSwappedBytes`, and `swapByteOrder`. Enum support uses `std::underlying_type_t`.

## Control Flow

Platform headers define or imply host byte order. Byte-swap functions use compiler builtins or platform intrinsics when available and fall back to explicit bit manipulation. `getSwappedBytes` dispatches by type width and signedness, while `swapByteOrder` mutates a value in place.

## Dependencies

The header depends on C integer types, type traits, optional platform endian headers, and compiler intrinsics such as `__builtin_bswap32`, `__builtin_bswap64`, or MSVC byte-swap functions.

## Integration Points

`simple_packed_serialization.h` uses this header to encode fixed-width primitives in a stable byte order. Unit tests in `endian_test.cpp` exercise the exported helpers directly.

## Risks

Host-endianness detection relies on platform macros that differ across libc and OS variants. The `unsigned long` overload must account for LP64 versus LLP64. Adding new primitive serialization types should preserve the same byte-order assumptions.

## Test and Build Signals

Build signals include successful compilation on Linux, Darwin, Windows, AIX, Solaris, z/OS, and other supported macro environments. Test signals include `endian_test.cpp` round-trip and exact-value checks for signed and unsigned 8/16/32/64-bit values.

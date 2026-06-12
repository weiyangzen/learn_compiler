# Research: sources/llvm-project/libcxx/test/std/numerics/bit/bit.endian/endian.pass.cpp

## Purpose
This C++20 test validates `std::endian` from `<bit>`. It checks that the type is a scoped enum, that the required enumerators exist, and that `std::endian::native` matches the observed byte order at runtime.

## Important APIs/Data Structures
The tested API is `std::endian` with enumerators `little`, `big`, and `native`. The test uses `std::is_enum`, `std::underlying_type`, and `std::is_convertible` to confirm enum properties. A `std::uint32_t` value and a four-byte `char` buffer form the runtime byte-order probe.

## Control Flow
`main()` first performs compile-time checks for enum-ness, non-convertibility to the underlying type, enumerator identity, and the assumption that `native` is either little or big. It then copies `0x01020304` into a byte array with `std::memcpy` and asserts that the first byte being `1` is equivalent to native big-endian mode.

## Dependencies
The file includes `<bit>`, `<cassert>`, `<cstdint>`, `<cstring>`, `<type_traits>`, and `test_macros.h`. It depends on the platform exposing a conventional little- or big-endian representation.

## Integration Points
This file sits in the libc++ `<bit>` endian conformance suite and is disabled before C++20. It directly exercises the public enum declaration exported by libc++'s `<bit>` header.

## Risks
The standard technically permits mixed-endian/native values outside pure little or big, but the test states that all existing machines satisfy the stricter assumption. Exotic architectures would be the main risk.

## Test/Build Signals
Compile-time failures point to missing or incorrectly typed `std::endian`. Runtime assertion failure indicates a mismatch between libc++'s reported native endian and actual object representation.

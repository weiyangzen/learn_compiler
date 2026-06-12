# Research: sources/llvm-project/compiler-rt/lib/orc/tests/unit/endian_test.cpp

## Purpose

`endian_test.cpp` validates byte-swap and byte-order helper functions in `endianness.h`. It checks exact swaps, round trips, signed and unsigned overloads, and in-place mutation.

## Important APIs and Data Structures

The tested APIs are `ByteSwap_32`, `ByteSwap_64`, overloaded `getSwappedBytes` for 8/16/32/64-bit signed and unsigned types, and `swapByteOrder` for those types.

## Control Flow

Exact-value tests compare known 32-bit and 64-bit swaps. Round-trip tests build values with bits in different byte positions and assert that double swapping returns the original for unsigned and signed integer types. Additional tests check each overload's expected value and then verify `swapByteOrder` mutates variables in place.

## Dependencies

The file depends on `endianness.h`, gtest, and standard integer types. It is included by the ORC unit-test CMake source list.

## Integration Points

Serialization code relies on these helpers to produce stable byte layouts. The tests provide direct confidence that primitive swapping works before higher-level SPS serialization is exercised.

## Risks

The tests validate functional byte swapping but do not directly inspect host-endianness macros or platform-specific intrinsic selection. Some signed conversions rely on implementation behavior already used by the helper implementation.

## Test and Build Signals

Build/test signals are successful compilation and passing gtest cases for byte-swap exact values, signed/unsigned round trips, individual overloads, and in-place swaps.

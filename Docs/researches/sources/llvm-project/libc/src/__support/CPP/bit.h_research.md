# Research: sources/llvm-project/libc/src/__support/CPP/bit.h

## Purpose
Provides bit manipulation and bit-casting helpers for freestanding libc code.

## Important APIs/Data Structures
Includes `bit_cast`, endian/byteswap-style helpers, count/bit-width style operations, rotations, `has_single_bit`, `bit_ceil`, `bit_floor`, and `bit_or_static_cast` over integral types.

## Control Flow
Most operations are constexpr templates over unsigned/integral inputs and select compiler builtins where available, with fallback arithmetic loops or shifts.

## Dependencies
Depends on stdint proxy, `limits`, `type_traits`, sanitizer/compiler macros, and libc attributes/config.

## Integration Points
Used by math, memory, and support code requiring portable bit-level operations without `<bit>`.

## Risks
Shift widths, signedness, and constant-evaluation paths are sensitive; incorrect type constraints can introduce undefined behavior.

## Test/Build Signals
CMake target `bit`; compile-time constexpr checks and sanitizer-enabled builds are useful signals.

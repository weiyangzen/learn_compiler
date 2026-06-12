# Research: sources/llvm-project/libc/fuzzing/__support/uint_fuzz.cpp

## Purpose
Fuzzes LLVM libc `BigInt` arithmetic and bit utility behavior against native 64-bit integer operations.

## Important APIs/data structures
Uses `BigInt<64, false, uint16_t>` for unsigned tests, `BigInt<64, true, uint16_t>` for signed tests, helper macros for binary and shift operations, and a byte `read<T>` helper.

## Control flow
The fuzzer reads two values for unsigned tests and two for signed tests, then compares add, subtract, multiply, division when nonzero, shifts when in range, and unsigned bit utility functions.

## Dependencies
Depends on `big_int.h`, `cpp::bit` utilities, `cpp::numeric_limits`, and inline memcpy.

## Integration points
Registered as `uint_fuzz` in the support fuzzing CMake file.

## Risks
Native signed overflow is undefined in C++, so fuzzing signed arithmetic may depend on compiler behavior unless `BigInt` or build flags constrain it. Short inputs zero-fill through partial reads.

## Test/build signals
The fuzzer traps when `BigInt` behavior diverges from native operations for the tested 64-bit cases.

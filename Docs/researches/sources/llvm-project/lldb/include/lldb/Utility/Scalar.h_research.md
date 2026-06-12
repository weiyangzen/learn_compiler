# Research: sources/llvm-project/lldb/include/lldb/Utility/Scalar.h

## Purpose
`Scalar` is LLDB's typed numeric value container for integers and floating-point values. It supports arbitrary precision integer storage, APFloat storage, conversions, arithmetic, bit operations, byte serialization, and parsing from target data.

## Important APIs/Data Structures
`Scalar` stores a `Type` (`void`, integer, unsigned, float), an `llvm::APSInt`, and an `llvm::APFloat`. It has constructors for C integer/floating types, `APInt`, `APSInt`, and `APFloat`. APIs include sign/zero manipulation, bitfield extraction, bit set/clear, byte access, `GetData`, `GetAsMemoryData`, promotion/truncation, signedness conversion, arithmetic/bitwise assignment operators, numeric getters, `SetValueFromCString`, `SetValueFromData`, APFloat creation helpers, comparison, and free arithmetic/comparison operators.

## Control Flow
Callers construct or parse a scalar, normalize it via promotion/truncation/signedness operations, perform arithmetic or comparisons, then serialize or print it. Arithmetic paths promote operands to compatible internal types before applying integer or floating semantics.

## Dependencies
The header depends on `LLDBAssert`, `Status`, LLDB enumerations/private types, LLVM `APFloat` and `APSInt`, plus standard cstddef/cstdint/utility. It forward-declares `DataExtractor` and `Stream`.

## Integration Points
`RegisterValue`, expression evaluation, value objects, memory decoding, and command output use `Scalar` for typed numeric values. `DataExtractor` integration lets it parse target-endian bytes into numeric form.

## Risks
Signedness, width promotion, truncation, and float semantics are subtle and can affect expression correctness. Long double handling may lose platform-specific precision because storage uses LLVM APFloat semantics. Division/modulo and shifts need invalid/edge-case handling.

## Test/Build Signals
Tests should cover signed/unsigned promotion, arbitrary-width integers, float promotion, arithmetic edge cases, shifts, bitfields, byte serialization, string parsing, endian data parsing, and comparisons across type families.

# Research: sources/llvm-project/lldb/source/Utility/Scalar.cpp

## Purpose
Implements LLDB's generic scalar value container for integer and floating-point operations. It supports conversion to/from bytes, arithmetic, comparison, promotion, parsing, bitfield extraction, and memory serialization.

## Important APIs/Data Structures
`Scalar` stores either `e_void`, `e_int` with `llvm::APSInt`, or `e_float` with `llvm::APFloat`. Key methods include `PromoteToMaxType`, `IntegralPromote`, `FloatPromote`, `SetValueFromCString`, `SetValueFromData`, `GetData`, `GetBytes`, numeric getters, arithmetic/bitwise operators, `SignExtend`, `ExtractBitfield`, and APFloat creation helpers.

## Control Flow
Binary arithmetic promotes operands using C-like promotion rules, then computes integer or floating-point results. Parsing dispatches by LLDB `Encoding`, validates integer fit against byte size, and maps floating byte sizes to LLVM semantics. Data extraction handles host byte order and reverse-copy logic when source byte order differs.

## Dependencies
Depends on `DataBufferHeap`, `DataExtractor`, `Endian`, `Status`, `Stream`, `StreamString`, LLVM `APInt`, `APSInt`, `APFloat`, and string conversion helpers.

## Integration Points
Used by `RegisterValue`, expression/value formatting, register conversions, and numeric evaluation paths needing arbitrary-width integer support.

## Risks
Floating byte-size mapping is explicitly approximate for `SetValueFromCString`. `LongDouble` currently falls back through double precision. Division/modulo by zero returns void. Shift operations have different RHS handling paths and should be validated for large shift counts.

## Test/Build Signals
Tests should cover signed/unsigned parse fit, endian-aware `SetValueFromData`, scalar promotion, integer/float arithmetic, division by zero, bitfield extraction, sign extension, byte serialization on both endian modes, and comparisons involving void or floating values.

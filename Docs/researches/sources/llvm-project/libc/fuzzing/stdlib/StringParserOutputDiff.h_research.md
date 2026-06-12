# Research: sources/llvm-project/libc/fuzzing/stdlib/StringParserOutputDiff.h

## Purpose
This header defines reusable differential-fuzzing templates for string parser functions that return one numeric result, optionally with an end pointer and base argument.

## Important APIs/Data Structures
Important APIs are `StringInputSingleOutputFunc<T>`, `StringParserOutputDiff<T>`, `StringToNumberFunc<T>`, and `StringToNumberOutputDiff<T>`. They compare return values with `ValuesEqual` and trap on divergence.

## Control Flow
For single-output parsers the helper reinterprets fuzzer bytes as a C string and calls both functions. For `strto*`-style parsers it derives a base from the first byte, calls both functions with separate out pointers, and requires both equal values and matching consumed characters.

## Dependencies
Direct includes are `fuzzing/math/Compare.h`, `stddef.h`, `stdint.h`; the semantic dependency is `fuzzing/math/Compare.h` for tolerant equality across integer/floating parser outputs.

## Integration Points
The stdlib differential fuzzers include this header to avoid duplicating function-pointer plumbing and result comparison logic.

## Risks
The helpers assume the fuzz input is safe to treat as string storage and compare only the pointed-to character for output pointers, not the full pointer offset. Very small inputs are skipped through the `sizeof(T)` guard.

## Test/Build Signals
Template instantiation in the fuzz targets validates the API. Runtime success means paired conversion functions agree on returned values and immediate end-pointer characters for generated inputs.

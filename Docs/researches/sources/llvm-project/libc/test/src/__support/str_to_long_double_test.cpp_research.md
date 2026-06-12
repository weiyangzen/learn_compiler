# Research: sources/llvm-project/libc/test/src/__support/str_to_long_double_test.cpp

## Purpose
Tests string-to-floating internals for the platform's `long double` representation, covering float64 aliasing, x86 80-bit, and IEEE float128 configurations.

## Important APIs/Data Structures
Uses `LlvmLibcStrToFloatTest<long double>`, `internal::eisel_lemire<long double>`, `internal::clinger_fast_path<long double>`, libc integer literal suffixes such as `_u128`, and compile-time macros like `LIBC_TYPES_LONG_DOUBLE_IS_X86_FLOAT80`.

## Control Flow
Preprocessor branches select representation-specific expected mantissas and exponents. Tests check simple conversions, longer mantissas, table-limit cases, fallback on ambiguous or out-of-table inputs, and Clinger fast-path outputs.

## Dependencies
Depends on macro config, shared `str_to_fp_test.h`, and integer literal support.

## Integration Points
Protects the `strtold` internal path and documents expected behavior for architectures with different `long double` ABIs.

## Risks
Major risks are ABI-specific mantissa width, `__SIZEOF_LONG_DOUBLE__` differences for x86 float80 storage, limited powers-of-ten tables, and accidental mismatch between platform macros and actual representation.

## Test/Build Signals
Build must select exactly one known `long double` branch. Runtime success is exact raw mantissa/exponent equality or expected fallback absence.

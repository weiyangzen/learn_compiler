# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.formatter.spec/formatter.char_array.pass.cpp

## Purpose
This test validates formatting of character arrays, including null-termination behavior, string formatting options, and C++23 debug-format support.

## Important APIs/Data Structures
The central type is `std::formatter<CharT[N], CharT>`. `Tester<N>` captures string literals as non-type template parameters so array sizes are known and preserved.

## Control Flow
For each literal, the helper parses the format spec, formats the array into a string, and checks parse termination. The matrix includes raw output, embedded NUL truncation, width/alignment/fill, precision, combined width and precision, and C++23 debug parser state.

## Dependencies
It includes `<format>`, `<cassert>`, `<concepts>`, `<iterator>`, `<memory>`, `<type_traits>`, and helper headers. It skips GCC 15 due to constexpr `__builtin_memcpy` limitations.

## Integration Points
Char-array formatting shares string formatter machinery but must preserve array-to-string semantics and compile-time array size deduction.

## Risks
Array decay can accidentally route through pointer formatting or lose the known bound. Embedded NUL handling must match C-string semantics, while formatting options must match string behavior.

## Test/Build Signals
Success is runtime assertion success for `char` and optional `wchar_t`, plus C++23 constexpr debug-state checks. GCC 15 is explicitly unsupported.

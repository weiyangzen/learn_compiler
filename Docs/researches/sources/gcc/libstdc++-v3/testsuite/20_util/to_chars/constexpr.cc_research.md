# Research: sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/constexpr.cc

## Purpose
Checks C++23 constexpr support for integral `std::to_chars`, including the feature-test macro and several bases.

## Important APIs/data structures
- Feature-test macro `__cpp_lib_constexpr_charconv`.
- `std::to_chars` and `std::to_chars_result` in constexpr functions.
- Base-specific test helpers: `test_base10`, `test_base16`, `test_base8`, `test_base2`, `test_base36`.
- `VERIFY` used inside constexpr evaluation.

## Control flow
- Preprocessor checks require `__cpp_lib_constexpr_charconv == 202207L`.
- Each constexpr helper initializes a buffer with sentinel `X`, checks both insufficient-space and successful formatting cases, and validates returned pointer, error code, and written characters.
- File-scope `static_assert` calls require every helper to evaluate successfully at compile time.

## Dependencies
- Public header: `<charconv>`.
- Testsuite header: `testsuite_hooks.h`.
- C++23 mode and libstdc++ constexpr charconv support.

## Integration points
- Compile-time counterpart to the large runtime integral formatting matrix in `1.cc`.
- Also validates the library advertises the correct feature-test macro for constexpr charconv.

## Risks
- Coverage is selective rather than exhaustive; it probes representative bases and values, not the full runtime matrix.
- The tests rely on `VERIFY` being constexpr-friendly in this configuration, coupling them to testsuite helper semantics.

## Test/build signals
- `// { dg-do compile { target c++23 } }` with `dg-add-options no_pch`.
- Preprocessor macro checks and file-scope `static_assert`s provide all pass/fail signals.

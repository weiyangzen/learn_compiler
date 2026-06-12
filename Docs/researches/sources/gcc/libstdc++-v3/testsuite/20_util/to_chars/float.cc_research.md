# Research: sources/gcc/libstdc++-v3/testsuite/20_util/to_chars/float.cc

## Purpose
This file is a runtime libstdc++ testsuite case for C++17 `std::to_chars` on `float`. It validates textual formatting across the default overload and explicit `chars_format` modes, with and without precision, against a large table of expected strings derived from MSVC STL and Ryu-oriented regression cases. The test also verifies failure behavior when the output buffer is one byte too small.

## Important APIs/Data Structures
- `struct float_to_chars_testcase`: compact testcase record holding `float value`, `chars_format fmt`, optional precision, and expected output string.
- `float_to_chars_test_cases`: baseline shortest-representation and format-selection cases for `scientific`, `fixed`, `general`, plain/default, and `hex`.
- `float_fixed_precision_to_chars_test_cases`: fixed-format precision matrix, including extreme decimal expansion, rounding, carry, powers of ten, and binary exponent coverage.
- `float_scientific_precision_to_chars_test_cases`: scientific-format precision matrix. It is declared but not consumed by `test01()`, which is notable because it leaves that table inert in this source.
- `float_general_precision_to_chars_test_cases`: general-format precision-switching and large-value cases.
- `float_hex_precision_to_chars_test_cases`: hexadecimal floating formatting and rounding cases.
- `std::to_chars`, `std::to_chars_result`, `std::chars_format`, `std::optional<int>`, `std::errc`.
- `VERIFY` from `testsuite_hooks.h` for assertions.

## Control Flow
`main()` calls `test01()`. `test01()` defines a local `handle_testcases` lambda that iterates a testcase array by structured binding. For each testcase, it:
1. Computes `correct_len = strlen(correct)`.
2. Allocates a stack buffer exactly `correct_len` bytes long and zero-fills it.
3. Calls `std::to_chars`, selecting the precision overload only when `precision` contains a value.
4. Verifies success, exact pointer advancement, and byte-for-byte equality with the expected string.
5. Repeats the call with a buffer shortened by one byte.
6. Verifies `errc::value_too_large` and that the returned pointer equals the buffer end.

`test01()` invokes the lambda for:
- `float_to_chars_test_cases`
- `float_fixed_precision_to_chars_test_cases`
- `float_general_precision_to_chars_test_cases`
- `float_hex_precision_to_chars_test_cases`

The scientific precision table is not passed to the lambda, so the test currently exercises non-precision scientific formatting but not the dedicated scientific precision dataset.

## Dependencies
- Standard headers: `<charconv>`, `<cstring>`, `<limits>`, `<optional>`.
- GCC testsuite support: `<testsuite_hooks.h>`.
- DejaGnu directives:
  - `{ dg-do run { target c++17 } }`
  - `{ dg-require-effective-target ieee_floats }`
  - `{ dg-require-effective-target size32plus }`

The testcase corpus implicitly depends on libstdc++ implementing both Ryu-style shortest conversion and fallback paths for large fixed integers and rounding-heavy precision formatting.

## Integration Points
- Executes inside the GCC/libstdc++ DejaGnu testsuite as a runtime conformance/regression test.
- Exercises libstdc++ `charconv` float formatting code paths that interact with format selection logic, shortest-roundtrip generation, precision rounding, and hexadecimal formatting.
- Serves as regression coverage for imported MSVC STL/Ryu edge cases, so failures here likely indicate behavior changes in shared conversion machinery rather than test harness issues.

## Risks
- `float_scientific_precision_to_chars_test_cases` is declared but never executed, which creates a coverage gap and may hide regressions in scientific formatting with explicit precision.
- The file is expectation-heavy: any intended formatting-policy change requires updating many literals, so accidental behavior drift is hard to distinguish from legitimate implementation changes without careful review.
- Variable-length stack buffers (`char buffer[correct_len];`) rely on compiler support accepted in this build context; portability outside GCC testsuite assumptions would be weaker.
- The test only checks `to_chars`; it does not verify `from_chars` round-tripping for these float cases.

## Test/Build Signals
- Runtime test only; success is silent and depends on all `VERIFY` checks passing.
- A correct build requires C++17 mode plus targets with IEEE floating-point behavior and at least 32-bit addressable size assumptions.
- The assertions explicitly signal two classes of behavior:
  - exact formatting match for adequately sized buffers
  - `errc::value_too_large` for undersized buffers

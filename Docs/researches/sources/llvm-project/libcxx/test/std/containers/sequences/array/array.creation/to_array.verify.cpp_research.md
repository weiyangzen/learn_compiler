# Research: sources/llvm-project/libcxx/test/std/containers/sequences/array/array.creation/to_array.verify.cpp

## Purpose
This negative verify test covers std::to_array creation for std::array. The in-file standard synopsis/comment points at: `<array>`.

## Important APIs/Data Structures
Documented API under test: `<array>`. Important symbols and fixtures appearing in the file: `std::to_array`, `std::move`, `test`. The central data structure is fixed-size `std::array`, including element type, extent, aggregate storage, and pointer-returning accessors.

## Control Flow
The file is compiled by lit as a negative test. Its control flow is intentionally minimal; invalid declarations or calls are placed in reachable code or at namespace scope so diagnostics can be matched.

## Dependencies
Standard/library includes: `array`. Local test-support includes: `test_macros.h`, `MoveOnly.h`.

## Integration Points
Integrated into the libc++ `test/std/containers` lit tree; the path mirrors the C++ standard clause being exercised. Includes move-only value coverage to catch accidental copy requirements. Relies on `test_macros.h` for standard-version feature gates and portable test annotations.

## Risks
Array tests are sensitive to aggregate rules, zero-size arrays, reference/cv deduction, and constexpr behavior across language modes. Negative tests must keep diagnostics stable enough for lit while still checking the intended constraint instead of an incidental parse error.

## Test/Build Signals
File suffix marks this as a negative verify test. Lit annotations: REQUIRES: std-at-least-c++20. Diagnostic expectations are embedded as 7 `expected-error` marker(s), 3 `expected-note` marker(s), 1 `expected-warning` marker(s).

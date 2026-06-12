# Research: sources/llvm-project/libcxx/test/std/containers/sequences/array/array.cons/deduct.verify.cpp

## Purpose
This negative verify test covers class template argument deduction for std::array. The in-file standard synopsis/comment points at: `<array>`.

## Important APIs/Data Structures
Documented API under test: `<array>`. Important symbols and fixtures appearing in the file: `std::array`, `T`, `test`. The central data structure is fixed-size `std::array`, including element type, extent, aggregate storage, and pointer-returning accessors.

## Control Flow
The file is compiled by lit as a negative test. Its control flow is intentionally minimal; invalid declarations or calls are placed in reachable code or at namespace scope so diagnostics can be matched.

## Dependencies
Standard/library includes: `array`, `cassert`, `cstddef`. Local test-support includes: `test_macros.h`.

## Integration Points
Integrated into the libc++ `test/std/containers` lit tree; the path mirrors the C++ standard clause being exercised. Relies on `test_macros.h` for standard-version feature gates and portable test annotations.

## Risks
Array tests are sensitive to aggregate rules, zero-size arrays, reference/cv deduction, and constexpr behavior across language modes. CTAD coverage can be brittle because small overload-set changes may pick a different guide or turn intended ill-formed cases into valid ones. Negative tests must keep diagnostics stable enough for lit while still checking the intended constraint instead of an incidental parse error.

## Test/Build Signals
File suffix marks this as a negative verify test. Lit annotations: REQUIRES: std-at-least-c++17. Diagnostic expectations are embedded as 1 `expected-error` marker(s).

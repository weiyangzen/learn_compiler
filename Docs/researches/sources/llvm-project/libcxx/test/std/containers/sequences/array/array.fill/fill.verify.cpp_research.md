# Research: sources/llvm-project/libcxx/test/std/containers/sequences/array/array.fill/fill.verify.cpp

## Purpose
This negative verify test covers member `fill` for std::array. The in-file standard synopsis/comment points at: `<array>`.

## Important APIs/Data Structures
Documented API under test: `<array>`. Important symbols and fixtures appearing in the file: `std::array`, `test`. The central data structure is fixed-size `std::array`, including element type, extent, aggregate storage, and pointer-returning accessors.

## Control Flow
The file is compiled by lit as a negative test. Its control flow is intentionally minimal; invalid declarations or calls are placed in reachable code or at namespace scope so diagnostics can be matched.

## Dependencies
Standard/library includes: `array`, `cassert`.

## Integration Points
Integrated into the libc++ `test/std/containers` lit tree; the path mirrors the C++ standard clause being exercised.

## Risks
Array tests are sensitive to aggregate rules, zero-size arrays, reference/cv deduction, and constexpr behavior across language modes. Negative tests must keep diagnostics stable enough for lit while still checking the intended constraint instead of an incidental parse error.

## Test/Build Signals
File suffix marks this as a negative verify test. Diagnostic expectations are embedded as 1 `expected-error` marker(s), 1 `expected-note` marker(s).

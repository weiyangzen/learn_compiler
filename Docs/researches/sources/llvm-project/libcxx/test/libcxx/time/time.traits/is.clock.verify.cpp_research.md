# Research: sources/llvm-project/libcxx/test/libcxx/time/time.traits/is.clock.verify.cpp

## Purpose
Verifies that user specialization of `std::chrono::is_clock` and `is_clock_v` is diagnosed as invalid by libc++/Clang.

## Important APIs/Data Structures
`std::chrono::is_clock`, `std::chrono::is_clock_v`, `<chrono>`, and explicit specialization syntax.

## Control Flow
When Clang supports `-Winvalid-specializations`, the file defines forbidden specializations and expects compile errors. Otherwise it expects no diagnostics.

## Dependencies
Includes `<chrono>` and `<ratio>`. Uses compiler diagnostic support rather than runtime logic.

## Integration Points
Enforces standard-library trait specialization restrictions for chrono clock detection.

## Risks
Diagnostic wording and support are compiler-specific; the test has a feature guard to avoid false failures on unsupported compilers.

## Test/Build Signals
Requires C++20 or newer. Passing means invalid specializations are rejected when the compiler can diagnose them.

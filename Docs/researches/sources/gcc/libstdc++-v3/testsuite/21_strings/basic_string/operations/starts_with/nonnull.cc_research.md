# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/operations/starts_with/nonnull.cc

## Purpose
This file verifies the C++20 `basic_string::starts_with` overload set and boundary semantics.
Relevant standard-mode signals in the file: `c++20`.

## Important APIs/Data Structures
- `__gnu_test::string`
- `starts_with()`

## Control Flow
- Notable checks include: `s.starts_with((const char*)nullptr); // { dg-warning "\\\[-Wnonnull" }`; `s.starts_with((char*)nullptr); // { dg-warning "\\\[-Wnonnull" }`; `s.starts_with(nullptr); // { dg-warning "\\\[-Wnonnull" }`.

## Dependencies
- Header dependencies: `<testsuite_string.h>`.

## Integration Points
- Uses `__gnu_test::string` from `testsuite_string.h`, tying the test to the testsuite’s instrumented string facade rather than only `std::basic_string`.
- DejaGnu directives embedded in comments control the compile/run mode, required language version, and expected warnings or failures for this file.

## Risks
- Compile-only coverage can miss runtime regressions even when overload resolution, diagnostics, or declarations are correct.
- Diagnostic tests are brittle with respect to warning wording, optimization level, and front-end changes that preserve semantics but alter emitted messages.

## Test/Build Signals
- Active DejaGnu directives: `// { dg-options "-Wnonnull -O0 -Wno-unused-result" }`; `// { dg-do compile { target c++20 } }`; `s.starts_with((const char*)nullptr); // { dg-warning "\\\[-Wnonnull" }`; `s.starts_with((char*)nullptr); // { dg-warning "\\\[-Wnonnull" }`; `s.starts_with(nullptr); // { dg-warning "\\\[-Wnonnull" }`.
- The expected warning/error annotations are part of the oracle, so a clean compile is not the only success condition.

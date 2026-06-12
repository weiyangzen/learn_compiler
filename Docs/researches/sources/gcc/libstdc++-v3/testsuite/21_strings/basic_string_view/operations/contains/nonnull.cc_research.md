# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string_view/operations/contains/nonnull.cc

## Purpose
This file verifies the C++23 `basic_string_view::contains` API and its feature-test surface.
Relevant standard-mode signals in the file: `c++23`.

## Important APIs/Data Structures
- `std::string_view`
- `std::string`
- `contains()`

## Control Flow
- Notable checks include: `s.contains((const char*)nullptr); // { dg-warning "\\\[-Wnonnull" }`; `s.contains((char*)nullptr); // { dg-warning "\\\[-Wnonnull" }`; `s.contains(nullptr); // { dg-warning "\\\[-Wnonnull" }`.

## Dependencies
- Header dependencies: `<string_view>`.

## Integration Points
- DejaGnu directives embedded in comments control the compile/run mode, required language version, and expected warnings or failures for this file.

## Risks
- Compile-only coverage can miss runtime regressions even when overload resolution, diagnostics, or declarations are correct.
- Diagnostic tests are brittle with respect to warning wording, optimization level, and front-end changes that preserve semantics but alter emitted messages.

## Test/Build Signals
- Active DejaGnu directives: `// { dg-options "-Wnonnull -O0 -Wno-unused-result" }`; `// { dg-do compile { target c++23 } }`; `s.contains((const char*)nullptr); // { dg-warning "\\\[-Wnonnull" }`; `s.contains((char*)nullptr); // { dg-warning "\\\[-Wnonnull" }`; `s.contains(nullptr); // { dg-warning "\\\[-Wnonnull" }`.
- The expected warning/error annotations are part of the oracle, so a clean compile is not the only success condition.

# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string_view/cons/wchar_t/nonnull.cc

## Purpose
This file verifies `basic_string_view` construction paths and constructor constraints.
Relevant standard-mode signals in the file: `c++17`, `c++20`, `c++23`.

## Important APIs/Data Structures
- `std::wstring_view`
- `std::wstring`

## Control Flow
- Notable checks include: `std::wstring_view s((const wchar_t*)nullptr); // { dg-warning "\\\[-Wnonnull" }`; `std::wstring_view t((wchar_t*)nullptr); // { dg-warning "\\\[-Wnonnull" }`; `std::wstring_view u(nullptr); // { dg-warning "\\\[-Wnonnull" "" { target c++20_down } }`; `// { dg-error "deleted" "P2166R1" { target c++23 } 0 }`.

## Dependencies
- Header dependencies: `<string_view>`.

## Integration Points
- DejaGnu directives embedded in comments control the compile/run mode, required language version, and expected warnings or failures for this file.

## Risks
- Compile-only coverage can miss runtime regressions even when overload resolution, diagnostics, or declarations are correct.
- Diagnostic tests are brittle with respect to warning wording, optimization level, and front-end changes that preserve semantics but alter emitted messages.

## Test/Build Signals
- Active DejaGnu directives: `// { dg-options "-Wnonnull" }`; `// { dg-do compile { target c++17 } }`; `std::wstring_view s((const wchar_t*)nullptr); // { dg-warning "\\\[-Wnonnull" }`; `std::wstring_view t((wchar_t*)nullptr); // { dg-warning "\\\[-Wnonnull" }`; `std::wstring_view u(nullptr); // { dg-warning "\\\[-Wnonnull" "" { target c++20_down } }`.
- The expected warning/error annotations are part of the oracle, so a clean compile is not the only success condition.

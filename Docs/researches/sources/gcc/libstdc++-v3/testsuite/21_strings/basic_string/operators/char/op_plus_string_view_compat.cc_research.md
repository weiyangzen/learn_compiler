# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/operators/char/op_plus_string_view_compat.cc

## Purpose
This file verifies non-member string operators and related overload resolution/regression behavior.
Relevant standard-mode signals in the file: `c++17`, `c++26`.

## Important APIs/Data Structures
- `std::string_view`
- `std::string`
- `std::basic_string_view`
- `std::basic_string`
- `operator+` overloads
- VERIFY assertions from `testsuite_hooks.h`

## Control Flow
- Notable checks include: `std::string result = s + b; // { dg-error "ambiguous" "operator+(string,string_view) should make this ambiguous" { target c++26 } }`; `result == "costa marbella using my_string_view"`.

## Dependencies
- Header dependencies: `<string>`, `<type_traits>`, `<utility>`, `<testsuite_hooks.h>`.

## Integration Points
- Integrates with the libstdc++ testsuite through `VERIFY`, so failures surface as harness assertion failures rather than custom diagnostics.
- DejaGnu directives embedded in comments control the compile/run mode, required language version, and expected warnings or failures for this file.

## Risks
- Compile-only coverage can miss runtime regressions even when overload resolution, diagnostics, or declarations are correct.
- The runtime checks are example-based, so untested sizes, encodings, and iterator categories can still hide edge-case bugs.
- Diagnostic tests are brittle with respect to warning wording, optimization level, and front-end changes that preserve semantics but alter emitted messages.

## Test/Build Signals
- Active DejaGnu directives: `// { dg-do compile { target c++17 } }`; `std::string result = s + b; // { dg-error "ambiguous" "operator+(string,string_view) should make this ambiguous" { target c++26 } }`.
- Primary pass condition is that every `VERIFY` check holds at runtime.
- The expected warning/error annotations are part of the oracle, so a clean compile is not the only success condition.

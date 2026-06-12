# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/operators/char/op_plus_fspath_neg.cc

## Purpose
This file verifies non-member string operators and related overload resolution/regression behavior.
Relevant standard-mode signals in the file: `c++17`.

## Important APIs/Data Structures
- `std::string`
- `operator+` overloads

## Control Flow
- Defines and drives `main()`, with `main()` acting as the entry point.
- Notable checks include: `p + s; // { dg-error "no match for" "operator+(string,string_view) should not make this possible" }`.

## Dependencies
- Header dependencies: `<filesystem>`, `<string>`.

## Integration Points
- DejaGnu directives embedded in comments control the compile/run mode, required language version, and expected warnings or failures for this file.

## Risks
- Compile-only coverage can miss runtime regressions even when overload resolution, diagnostics, or declarations are correct.
- Diagnostic tests are brittle with respect to warning wording, optimization level, and front-end changes that preserve semantics but alter emitted messages.

## Test/Build Signals
- Active DejaGnu directives: `// { dg-do compile { target c++17 } }`; `p + s; // { dg-error "no match for" "operator+(string,string_view) should not make this possible" }`.
- The expected warning/error annotations are part of the oracle, so a clean compile is not the only success condition.

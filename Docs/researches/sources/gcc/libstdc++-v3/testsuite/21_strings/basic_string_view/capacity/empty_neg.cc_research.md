# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string_view/capacity/empty_neg.cc

## Purpose
This file verifies `basic_string_view` capacity/emptiness observers.
Relevant standard-mode signals in the file: `c++17`.

## Important APIs/Data Structures
- `std::string_view`
- `std::string`
- `empty()`

## Control Flow
- Notable checks include: `s.empty(); // { dg-warning "ignoring return value" }`.

## Dependencies
- Header dependencies: `<string_view>`.

## Integration Points
- DejaGnu directives embedded in comments control the compile/run mode, required language version, and expected warnings or failures for this file.

## Risks
- Compile-only coverage can miss runtime regressions even when overload resolution, diagnostics, or declarations are correct.
- Diagnostic tests are brittle with respect to warning wording, optimization level, and front-end changes that preserve semantics but alter emitted messages.

## Test/Build Signals
- Active DejaGnu directives: `// { dg-do compile { target c++17 } }`; `s.empty(); // { dg-warning "ignoring return value" }`.
- The expected warning/error annotations are part of the oracle, so a clean compile is not the only success condition.

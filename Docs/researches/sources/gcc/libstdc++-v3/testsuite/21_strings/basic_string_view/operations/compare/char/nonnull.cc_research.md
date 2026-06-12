# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string_view/operations/compare/char/nonnull.cc

## Purpose
This file verifies `basic_string_view::compare` overloads, constexpr usability, and diagnostics.
Relevant standard-mode signals in the file: `c++17`.

## Important APIs/Data Structures
- `std::string_view`
- `std::string`
- `compare()`

## Control Flow
- Notable checks include: `return s.compare((const char*)nullptr); // { dg-warning "\\\[-Wnonnull" }`; `return s.compare(0, 2, (const char*)nullptr); // { dg-warning "\\\[-Wnonnull" }`.

## Dependencies
- Header dependencies: `<string_view>`.

## Integration Points
- DejaGnu directives embedded in comments control the compile/run mode, required language version, and expected warnings or failures for this file.

## Risks
- Compile-only coverage can miss runtime regressions even when overload resolution, diagnostics, or declarations are correct.
- Diagnostic tests are brittle with respect to warning wording, optimization level, and front-end changes that preserve semantics but alter emitted messages.

## Test/Build Signals
- Active DejaGnu directives: `// { dg-options "-Wnonnull" }`; `// { dg-do compile { target c++17 } }`; `return s.compare((const char*)nullptr); // { dg-warning "\\\[-Wnonnull" }`; `return s.compare(0, 2, (const char*)nullptr); // { dg-warning "\\\[-Wnonnull" }`; `// { dg-prune-output "argument 1 null where non-null expected" }`.
- The expected warning/error annotations are part of the oracle, so a clean compile is not the only success condition.

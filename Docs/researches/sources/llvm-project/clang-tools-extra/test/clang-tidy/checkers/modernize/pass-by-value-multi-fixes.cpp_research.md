# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/pass-by-value-multi-fixes.cpp

## Purpose
This test verifies `modernize-pass-by-value` can coordinate fixes between a checked header declaration and an out-of-line constructor definition in the main file.

## Important APIs/Data Structures
- RUN checks `Inputs/pass-by-value/header-with-fix.h` and compiles with `-std=c++11`.
- `Foo::Foo(const S &s) : s(s) {}` is the out-of-line definition under test.
- Expected fixes include adding `<utility>` and rewriting the definition to `Foo::Foo(S s) : s(std::move(s)) {}`.

## Control Flow
clang-tidy analyzes the declaration in the checked header and the definition in the source. It must emit compatible edits for both the declaration and definition while adding the required move header.

## Dependencies
It depends on `Inputs/pass-by-value/header-with-fix.h` and C++11 move semantics.

## Integration Points
This integrates pass-by-value with multi-file fix generation, out-of-line constructor definitions, header checking, and include insertion.

## Risks
A partial fix could update only the declaration or only the definition, leaving mismatched signatures. Another risk is missing `<utility>` for the generated `std::move`.

## Test/Build Signals
Passing requires the warning at the constructor definition and the expected combined fixes, including `<utility>`.

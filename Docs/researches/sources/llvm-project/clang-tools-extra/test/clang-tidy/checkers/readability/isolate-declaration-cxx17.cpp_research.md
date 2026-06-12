# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/isolate-declaration-cxx17.cpp

## Purpose
Exercises `readability-isolate-declaration` on C++17 constructs, especially structured bindings, braced initialization, `std::pair`, vectors, strings, and declarations where splitting must preserve modern syntax.

## Important APIs/Data Structures
Uses `<utility>`, `<vector>`, and `<string>` types as declaration operands. The central data patterns are multiple declarators in one statement and C++17 structured bindings.

## Control Flow
The test declares several variables in grouped statements, expects one warning per group, and checks that fix-its split declarations into independent statements without losing initializers or binding syntax.

## Dependencies
Requires C++17-or-later mode through the RUN line and standard library declarations sufficient for parsing the fixture types.

## Integration Points
Complements the base isolate-declaration tests by proving the check works after C++17 grammar additions. It plugs into FileCheck through normal and fix verification comments.

## Risks
Splitting structured bindings or container declarations can misplace `auto`, references, or initializer braces. The file protects against syntactically invalid fixes in C++17-only code.

## Test/Build Signals
A passing `%check_clang_tidy -std=c++17-or-later` run emits 6 warnings and matches 17 fix lines.

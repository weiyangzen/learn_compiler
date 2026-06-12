# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/loop-convert-rewritten-binop.cpp

## Purpose
This C++20 test verifies `modernize-loop-convert` handling of iterator comparisons represented as rewritten binary operators, especially when a type has `<=>` or only `operator==`.

## Important APIs/Data Structures
- Local `std::strong_ordering` fixture provides enough spaceship support for parsing.
- `HasSpaceshipMem` defines iterator-like operations and a member `operator<=>`.
- `OpEqOnly` defines equality-only comparison.
- The `rewritten()` function contains loops that should be converted correctly.

## Control Flow
The test compiles under C++20-or-later and exercises for-loop conditions whose AST may contain rewritten comparison operators. The check must still recognize begin/end loop structure and produce range-for replacements.

## Dependencies
It uses `%check_clang_tidy -std=c++20-or-later` and includes `Inputs/loop-convert`. The standard comparison type is stubbed locally.

## Integration Points
This integrates loop-convert with C++20 comparison rewriting in Clang's AST, particularly for iterator inequality/equality recognition.

## Risks
A regression could fail to match loops because the condition is represented differently under C++20, or could misinterpret equality-only comparisons. This is a language-version-sensitive AST risk.

## Test/Build Signals
Passing requires expected modernize-loop-convert diagnostics and fixes under the C++20-or-later RUN line.

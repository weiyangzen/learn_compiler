# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/redundant-void-arg-delayed.cpp

## Purpose
This file tests `modernize-redundant-void-arg` under delayed template parsing. It ensures that `void` in empty C++ parameter lists is still diagnosed inside templates when parsing of template bodies is delayed.

## Important APIs/Data Structures
The fixtures are simple functions and templated structs `MyFoo` and `MyBar` with member functions spelled `foo(void)`. The relevant data structure is the function parameter list token range that contains only `void`.

## Control Flow
The checker runs with `-fdelayed-template-parsing`. It first tests a normal function, then a template class explicitly instantiated with `int`, and finally another template class that still has a delayed parsed member body.

## Dependencies
The test is self-contained and relies on Clang's delayed-template-parsing mode plus the clang-tidy check harness. No headers are required.

## Integration Points
It connects the redundant-void checker to template parsing behavior, source range rewriting, and fix verification. It complements the larger C++ redundant-void test by isolating delayed parsing.

## Risks
Delayed parsing can cause diagnostics to be missed, duplicated, or anchored to instantiated rather than written source locations. Fixes must remove only the `void` token while preserving the parentheses and function body.

## Test/Build Signals
The `RUN` line is `%check_clang_tidy %s modernize-redundant-void-arg %t -- -- -fdelayed-template-parsing`. Expected fixes rewrite `foo(void)` to `foo()` in all marked locations.

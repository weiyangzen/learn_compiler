# Research: sources/llvm-project/clang/test/Refactor/Extract/FromMethodToFunction.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Refactor/Extract/FromMethodToFunction.cpp`
Purpose: tests extracting from inline methods and out-of-line method definitions, including nested class qualification under `MULTIPLE`. Important symbols are range groups `inner` and `outofline`, macro `PREFIX`, and checks that extracted helpers land at the correct enclosing scope. Integration role: validates refactoring placement logic around class contexts. Study note: this file is mainly about insertion location, not capture analysis.

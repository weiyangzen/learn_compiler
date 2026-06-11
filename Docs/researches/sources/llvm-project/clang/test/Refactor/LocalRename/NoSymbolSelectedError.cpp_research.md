# Research: sources/llvm-project/clang/test/Refactor/LocalRename/NoSymbolSelectedError.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Refactor/LocalRename/NoSymbolSelectedError.cpp`
Purpose: verifies `clang-refactor local-rename` emits a clean “there is no symbol at the given location” error for bad selections. Important cases cover direct source location input and `test:`-selection markup. Integration role: command UX/error-path test. Study note: this guards a user-facing failure mode, not a transformation.

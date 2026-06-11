# Research: sources/llvm-project/clang/test/Sema/zvk-invalid-zvknha.c

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/Sema/zvk-invalid-zvknha.c`
Ensures enabling `+zvknha` is insufficient for the 64-bit SHA2 forms that require `zvknhb`. This is a narrow negative gate around overloaded RVV crypto builtins chosen by operand type.

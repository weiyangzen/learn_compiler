# Research: sources/llvm-project/clang/test/SemaCXX/array-type-trait-with-template.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/array-type-trait-with-template.cpp`
Purpose: ensures `__array_rank` and `__array_extent` remain constexpr-usable when wrapped through templates, aliases, and optional `auto` function parameters. Key helpers are `array_rank`, `array_extent`, `Rank`, `Extent`, and the `ATT_TESTS` macro family. Integration role is type-trait builtin folding in dependent contexts.

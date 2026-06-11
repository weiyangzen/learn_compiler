# Research: sources/llvm-project/clang/test/Modules/cxx20-include-translation.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/cxx20-include-translation.cpp`
Purpose: tests include-translation of `#include` into header-unit imports only in allowed regions. Key symbols/macros: `ONE`..`FIVE`, functions `foo/bar/baz/boo/five`. Role: regression for `-Rmodule-include-translation` and C++20 include-to-import rewriting rules. Risk: GMF vs module purview distinction is essential.

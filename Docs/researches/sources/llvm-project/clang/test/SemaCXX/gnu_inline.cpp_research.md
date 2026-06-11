# Research: sources/llvm-project/clang/test/SemaCXX/gnu_inline.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/gnu_inline.cpp`
Purpose: checks C++ handling of `__gnu_inline__`, especially the warning when used without `extern`. Symbols/config: `gnu_inline1` declared `extern inline`, `gnu_inline2` plain `inline`. Dependencies/integration: extension warning regression with historical behavior note in the diagnostic text. Risks/study: ABI/availability semantics of GNU inline differ between C and C++; this file pins Clang’s warning choice.

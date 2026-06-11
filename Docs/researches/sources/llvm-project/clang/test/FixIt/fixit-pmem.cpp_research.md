# Research: sources/llvm-project/clang/test/FixIt/fixit-pmem.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-pmem.cpp`
Purpose: intended fix-it test for pointer-to-member misuse (`p.*ps`, `s->*ps`). Symbols/config: `S`, member and member-function pointers; `XFAIL: *`. Deps/integration: disabled regression. Risks/study: currently documents unsupported/broken rewrite behavior rather than enforcing success.

# Research: sources/llvm-project/clang/test/Analysis/main.cpp

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/main.cpp`
- Purpose: C++ counterpart to `main.c`, but explicitly does not trust global initializers even inside `main`.
- Key configuration: `core,debug.ExprInspection`.
- Important symbols: same globals as the C test.
- Dependencies: C++ global initialization rules are treated conservatively by the analyzer here.
- Integration role: documents divergence between C and C++ entry modeling.
- Risks/study notes: every query in `main()` expects both TRUE and FALSE; that difference is the whole point of the file.

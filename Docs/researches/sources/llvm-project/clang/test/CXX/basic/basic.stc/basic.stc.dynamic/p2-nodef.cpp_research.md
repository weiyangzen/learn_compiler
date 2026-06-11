# Research: sources/llvm-project/clang/test/CXX/basic/basic.stc/basic.stc.dynamic/p2-nodef.cpp

Source group: `group-005090-0fe4c5b0193b`
Grouped report: `Docs/researches/groups/group-005090-0fe4c5b0193b_research.md`

## `sources/llvm-project/clang/test/CXX/basic/basic.stc/basic.stc.dynamic/p2-nodef.cpp`
- Purpose: smoke test that basic `new[]` use parses and type-checks without explicit operator-new definitions.
- Key symbols: `use_new`, global variable `std` intentionally shadowing namespace spelling.
- Dependencies / role / risks: `expected-no-diagnostics`; minimal regression ensuring built-in allocation semantics remain available.

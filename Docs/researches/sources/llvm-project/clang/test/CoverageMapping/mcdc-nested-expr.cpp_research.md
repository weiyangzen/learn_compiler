# Research: sources/llvm-project/clang/test/CoverageMapping/mcdc-nested-expr.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/mcdc-nested-expr.cpp`
Purpose: verifies MC/DC support for nested boolean expressions inside calls, ternaries, builtin wrappers, and logical negation. Important cases are `func_split_nest`, `func_condop`, `func_expect`, `func_lnot`; dependencies are `clang_cc1`, `FileCheck`, `__builtin_expect`, and an external `bar(bool)`. Study note: this file is about when the mapper splits nested boolean regions versus treating wrappers as parentheses, with warning suppression implicitly validated by `CHECK-NOT`.

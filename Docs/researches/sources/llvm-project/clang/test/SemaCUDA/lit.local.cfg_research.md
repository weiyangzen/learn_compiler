# Research: sources/llvm-project/clang/test/SemaCUDA/lit.local.cfg

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCUDA/lit.local.cfg`
Local lit configuration that forbids using `%clang` driver in `SemaCUDA` tests by rewriting the substitution early. Its integration role is harness-level: keep tests on `%clang_cc1` semantics only.

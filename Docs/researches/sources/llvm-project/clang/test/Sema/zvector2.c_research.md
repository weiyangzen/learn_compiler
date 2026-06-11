# Research: sources/llvm-project/clang/test/Sema/zvector2.c

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/Sema/zvector2.c`
Follow-up z14 test that adds `vector float` support while still rejecting `_Complex float`. It mirrors the operator-coverage style of `zvector.c` for the new `ff` type, so the key integration point is target-CPU-dependent enablement of vector-float semantics.

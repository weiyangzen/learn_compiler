# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-async-clause.c

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-async-clause.c`
Purpose: C semantic validation for `async` on compute constructs. Important symbols/config: bare and expression forms, duplicates including `device_type`-scoped duplicates, non-integer expressions, incomplete dereference, enum acceptance, and invalid use on standalone `loop`. Dependencies/integration: exercises integer-expression checking, clause duplication tracking, and construct availability for `parallel/serial/kernels`. Risks/study notes: mixes parser, type, and duplication diagnostics; useful baseline before the richer C++ conversion-policy test.

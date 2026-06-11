# Research: sources/llvm-project/clang/test/Sema/vla-2.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/vla-2.c`
- Purpose: regression test that warnings inside potentially-evaluated `sizeof`, `__typeof`, and array-bound expressions do not crash warning emission.
- Important symbols: `PotentiallyEvaluatedSizeofWarn`, `PotentiallyEvaluatedTypeofWarn`, `PotentiallyEvaluatedArrayBoundWarn`.
- Dependencies/integration: `-pedantic -verify`; warnings come from shift-width and comma-operator analysis inside VLA-related type expressions.
- Risks/study notes: this is about diagnostic robustness more than VLAs themselves; good file to study if tracing evaluation-context handling in Sema.

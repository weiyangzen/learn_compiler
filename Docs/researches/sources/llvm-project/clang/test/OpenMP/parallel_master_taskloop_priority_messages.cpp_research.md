# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_priority_messages.cpp

Source group: `group-005901-ebd7382feca6`
Grouped report: `Docs/researches/groups/group-005901-ebd7382feca6_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_priority_messages.cpp`
- Purpose: diagnostics for `priority(...)` on `parallel master taskloop`.
- Important symbols/config: same structure as the `num_tasks` test, but clause semantics differ: `priority(0)` is accepted, `priority(-1)` is rejected, and duplicates are disallowed.
- Dependencies: OpenMP clause parsing/Sema, template instantiation notes, and `-verify` on both full OpenMP and SIMD-only modes.
- Integration role: asserts that `priority` accepts any non-negative integer expression, rejects malformed syntax/non-values, and produces stable diagnostics for duplicates and bad expressions.
- Risks: this file’s similarity to the `num_tasks` test means copy-edit regressions are possible if clause-specific positivity rules diverge.
- Study notes: the main thing to remember is the semantic contrast with `num_tasks`: `priority` is non-negative, while `num_tasks` must be strictly positive.

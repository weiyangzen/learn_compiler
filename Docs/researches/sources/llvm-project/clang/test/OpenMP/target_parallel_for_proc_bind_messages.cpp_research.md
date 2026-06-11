# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_proc_bind_messages.cpp

Source group: `group-005934-698c827da398`
Grouped report: `Docs/researches/groups/group-005934-698c827da398_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_proc_bind_messages.cpp`
Purpose: focused validation for `proc_bind(...)` clause parsing and allowed enumerators on `target parallel for`.

Important symbols/configuration: version groups `omp50` and `omp51` distinguish `primary` support in 5.1 from 5.0’s `master|close|spread` set. `main` tests missing parens, empty parens, missing close paren, duplicate clauses, invalid identifier `x`, and valid `master`/`spread` cases, including nesting under `#pragma omp parallel proc_bind(close)`.

Dependencies/integration role: minimal parser/sema regression test for one clause. It ensures the directive rejects duplicates and honors version-specific enumerator sets.

Risks/study notes: mostly parser-driven. The file is small but important if `proc_bind` enumerator tables or version gating are changed centrally.

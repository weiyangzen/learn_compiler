# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_simd_proc_bind_messages.cpp

Source group: `group-005896-29b371248849`
Grouped report: `Docs/researches/groups/group-005896-29b371248849_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_simd_proc_bind_messages.cpp`
- Purpose: versioned parser coverage for `proc_bind(...)` on `parallel for simd`.
- Important symbols: `main` is enough; it tests missing parens, duplicate clauses, bad enumerators, and acceptance of `master/close/spread`, plus `primary` in OMP 5.1.
- Configuration: split verification namespaces `omp50` and `omp51`, under full and simd-only modes.
- Dependencies/integration: purely clause parser/version-gating logic for processor-binding policy keywords.
- Risks: low semantic complexity but high wording sensitivity because accepted keyword sets change with spec version.
- Study notes: compact example of spec evolution from `master` to `primary` availability.

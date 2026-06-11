# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_proc_bind_messages.cpp

Source group: `group-005935-7046df0a23c3`
Grouped report: `Docs/researches/groups/group-005935-7046df0a23c3_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_proc_bind_messages.cpp`
Purpose: validates `proc_bind(...)` syntax and allowed enumerators.

Important symbols/configuration:
- Version split `omp50`/`omp51` tracks addition of `primary` alongside `master`, `close`, and `spread`.
- Tests missing parens, duplicate `proc_bind`, invalid tokens, and nesting with an outer `#pragma omp parallel proc_bind(close)`.
- Includes one accepted `proc_bind(master)` case.

Dependencies/integration role:
- Covers clause parsing and enum validation for the parallel component of the combined directive.
- Ensures combined directives still obey the same proc-bind allowlist as parallel constructs.

Risks:
- Versioned accepted enumerators are spec-sensitive; renaming or deprecation would require updates.

Study notes:
- Small, clean file for `proc_bind` version gating.

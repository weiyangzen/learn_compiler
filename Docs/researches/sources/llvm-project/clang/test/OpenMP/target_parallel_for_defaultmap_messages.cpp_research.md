# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_defaultmap_messages.cpp

Source group: `group-005933-4f940ce8a434`
Grouped report: `Docs/researches/groups/group-005933-4f940ce8a434_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_defaultmap_messages.cpp`
- Purpose: versioned diagnostics test for `defaultmap(...)` syntax and accepted modifiers/categories on `target parallel for`.
- Important symbols/config: template `tmain`, verify prefixes `expected`, `omp45`, `omp5`, `omp51`, `omp52`, and malformed forms like missing `:`, missing category, or wrong tokens (`scalar:`, `tofrom scalar`).
- Dependencies: OpenMP 4.5/5.0/5.1/5.2 semantic differences and verify-prefix selection.
- Integration role: locks down how Clang evolves `defaultmap` parsing and diagnostic text across spec revisions, especially the addition of `present` and `all`.
- Risks/study notes: strong spec-version coupling; this is a good map of clause grammar drift between OpenMP releases.

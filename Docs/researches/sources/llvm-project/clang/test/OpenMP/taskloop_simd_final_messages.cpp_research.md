# Research: sources/llvm-project/clang/test/OpenMP/taskloop_simd_final_messages.cpp

Source group: `group-005982-38e3558d9f95`
Grouped report: `Docs/researches/groups/group-005982-38e3558d9f95_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_final_messages.cpp`
- Purpose/config: negative tests for `final(...)` on `taskloop simd`.
- Important symbols/dependencies: template/non-template duplication checks malformed syntax, duplicate `final`, non-value names, assignment expressions, and arbitrary scalar/conditional expressions that are otherwise acceptable final conditions.
- Integration/risk/study notes: narrow file, mainly parser/Sema coverage for clause grammar; useful as a minimal contrast with `priority`/`grainsize` because `final` accepts general expressions rather than constrained integer values.

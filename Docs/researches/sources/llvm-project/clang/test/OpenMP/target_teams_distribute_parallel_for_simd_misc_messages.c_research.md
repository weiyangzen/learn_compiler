# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_misc_messages.c

Source group: `group-005961-53ab47e21967`
Grouped report: `Docs/researches/groups/group-005961-53ab47e21967_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_misc_messages.c`
- Purpose: C-language coverage for miscellaneous directive and clause diagnostics not tied to C++-specific semantics.
- Configuration: `// RUN:` lines split OpenMP 4.5 vs later (`omp45`, `omp51`) under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols: plain C functions testing no-clause usage, protected-scope branches, invalid trailing tokens, `collapse`, `private`, `lastprivate`, `firstprivate`, loop form, and `nontemporal`.
- Coverage focus: stray directives at file scope, non-`for` associated statements, `goto`/`return` restrictions, malformed clause syntax, `collapse` arity/value validation, nested OpenMP-in-simd rejection, `simdlen`/`safelen` consistency, and version-gated support for `nontemporal`.
- Dependencies: exercises C parser behavior, constant-expression evaluation for `collapse`, and OpenMP version gating for clause availability.
- Integration role: complements the C++ tests by ensuring the same directive’s parser/semantic rules are enforced in C translation units.
- Risks: parser-recovery heavy; many tests expect stacked warnings plus errors on one pragma, so small recovery changes can cascade.
- Study notes: use this file to isolate language-agnostic OpenMP behavior; it is especially good for clause grammar and version-support auditing.

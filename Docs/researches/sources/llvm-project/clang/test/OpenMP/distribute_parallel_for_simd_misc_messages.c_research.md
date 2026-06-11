# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_misc_messages.c

Source group: `group-005861-dc2f994c1298`
Grouped report: `Docs/researches/groups/group-005861-dc2f994c1298_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_misc_messages.c`
Purpose: C-language parser/diagnostic coverage for miscellaneous clauses and directive-shape errors on `distribute parallel for simd`, including version-gated clauses added after OpenMP 4.5. The `RUN:` matrix spans 4.5, 5.0, and default/5.1 modes, plus `-fopenmp-simd`.

Important symbols/configuration: the file is organized by clause family: bare directive misuse, protected-scope branch errors (`goto`/`return`), ignored trailing tokens, and detailed parser recovery for `safelen`, `simdlen`, `collapse`, `linear`, `aligned`, `private`, `lastprivate`, `firstprivate`, `nontemporal`, and `order`. It checks integer-constant-expression requirements, positivity constraints, duplicate-clause rejection, array/pointer-only rules for `aligned`, and `simdlen <= safelen`. `omp45`/`omp50`/`omp51` expected tags capture spec evolution, especially `nontemporal` and `order(concurrent)`.

Dependencies/integration role: this is a pure Clang front-end `-verify` test for C parsing and OpenMP semantic validation, complementary to the C++-focused files. It ensures diagnostics remain stable when the parser encounters malformed clause syntax, extra punctuation, undeclared identifiers, or incompatible clause combinations.

Risks/study notes: because it is mostly parser-recovery coverage, many lines intentionally stack multiple errors and warnings; small parser changes can alter cascaded diagnostics. The most useful study pattern is clause-by-clause comparison of “missing parens / empty args / wrong type / duplicate use / version-gated acceptance,” which shows how OpenMP clause validation is layered in Clang.

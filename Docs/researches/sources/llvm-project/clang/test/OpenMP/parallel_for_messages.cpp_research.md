# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_messages.cpp

Source group: `group-005895-e4df70b3fa66`
Grouped report: `Docs/researches/groups/group-005895-e4df70b3fa66_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_messages.cpp`
Purpose: general directive-level diagnostic coverage for `#pragma omp parallel for`, including unexpected top-level use, junk trailing tokens, protected-scope control flow, `default(none)`, ordered/order clauses, and OpenMP 4.5/5.x differences.

Important symbols/configuration: top-level pragma before any function ensures “unexpected directive” is diagnosed; `main` contains goto/return/break misuse; `test_ordered` covers duplicate `ordered` and `order(concurrent)` parsing with versioned expectations.

Dependencies/integration: touches pragma parsing, structured block rules, clause multiplicity checks, and version-aware support for `order`.

Risks/study notes: useful umbrella file for directive framing behavior, but less deep than clause-specific files. The `order` section documents evolving spec support.

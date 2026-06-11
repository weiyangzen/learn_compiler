# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_misc_messages.c

Source group: `group-005904-69dfa5f98e2d`
Grouped report: `Docs/researches/groups/group-005904-69dfa5f98e2d_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_misc_messages.c`
- Purpose: C-mode miscellaneous parser/Sema coverage for the combined directive, including clause parsing, clause multiplicity, branch protection, clause availability by OpenMP version, and generic loop-shape diagnostics.
- Key functions are `test_no_clause`, `test_branch_protected_scope`, `test_invalid_clause`, `test_non_identifiers`, `test_collapse`, `test_private`, `test_lastprivate`, `test_firstprivate`, `test_loop_messages`, and `test_nontemporal`.
- The file validates baseline directive placement rules, “statement must be a for loop” enforcement, illegal gotos/returns across the protected region, malformed clause syntax, duplicate `nogroup`, unexpected `in_reduction`, and C-specific loop-variable diagnostics.
- `test_nontemporal` is the main versioned feature gate: it is rejected in OpenMP 4.5 expectations and parsed/validated in 5.1 expectations, including duplication/conflict checks.
- Integration role: this file broadens coverage beyond C++-only tests and ensures the shared directive parser and C Sema behavior remain consistent.
- Risk: because it mixes many unrelated clause families in one file, failures can be noisy and harder to localize. Study note: the version-split `omp45`/`omp51` expectations around `nontemporal` are the highest-signal part.

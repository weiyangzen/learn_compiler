# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_simd_misc_messages.c

Source group: `group-005896-29b371248849`
Grouped report: `Docs/researches/groups/group-005896-29b371248849_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_simd_misc_messages.c`
- Purpose: C-language counterpart for mixed clause/parser diagnostics, spanning directive placement, branch scope, `safelen`, `simdlen`, `collapse`, `linear`, `aligned`, `private`, `firstprivate`, `lastprivate`, `nontemporal`, and `order`.
- Important symbols: functions are organized by clause (`test_safelen`, `test_simdlen`, `test_collapse`, etc.), with deliberate malformed syntax and C-specific type cases.
- Configuration: version-split verification for OMP 4.5, 5.0, and 5.1, under both `-fopenmp` and `-fopenmp-simd`; pure C source broadens coverage beyond C++-specific special member semantics.
- Dependencies/integration: validates parser recovery, version gating for newer clauses (`nontemporal`, `order`), and C-type semantic checks.
- Risks: because many clauses are intentionally malformed in one file, improved parser recovery may change downstream diagnostic counts.
- Study notes: best single file for clause grammar coverage in C, especially versioned acceptance/rejection of `nontemporal` and `order(concurrent)` on `parallel for simd`.

# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_firstprivate_messages.cpp

Source group: `group-005946-ebd774b2ad23`
Grouped report: `Docs/researches/groups/group-005946-ebd774b2ad23_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_firstprivate_messages.cpp`
- Purpose: semantic/diagnostic test for `firstprivate` on `target teams distribute`, covering syntax errors, invalid entities, constructor/copyability constraints, allocator clause interactions, and clause conflicts.
- Configuration: built with both `-fopenmp` and `-fopenmp-simd`; uses `-verify` and inline `expected-error`/`expected-warning` annotations. `#pragma omp requires dynamic_allocators` enables allocator-clause diagnostics in this file.
- Important symbols/configuration:
  - OpenMP allocator handles (`omp_*_alloc`) are declared manually to support `allocate(...)` clause parsing in the test.
  - `xxx(int argc)`: uninitialized `fp` case, ensuring use-before-init warning when copied into `firstprivate`.
  - `S1` incomplete type, `S3` copy constructor from non-const lvalue only, `S4`/`S5` inaccessible copy constructors, `S6` trivial class, `h` threadprivate variable.
  - `main(...)`: dense matrix of malformed clauses and semantic edge cases.
- Dependencies visible in source:
  - Clang `-verify` diagnostic harness.
  - OpenMP parsing/semantic rules for `firstprivate`, `allocate`, `threadprivate`, and loop-variable predetermined data-sharing.
- Integration role: validates front-end diagnostics before codegen, especially the Sema rules that reject invalid firstprivate operands or conflicting clauses on composite `target teams distribute`.
- Risks/regressions this guards:
  - Parser accepting malformed `firstprivate(...)` or malformed `allocate(...)` syntax.
  - Failing to reject incomplete types, non-copyable const objects, or threadprivate variables.
  - Missing warning for `omp_thread_mem_alloc` on this directive.
  - Incorrect clause interaction handling, especially `private` + `firstprivate`, `lastprivate` + `firstprivate`, and loop iteration variable misuse.
  - Silent acceptance of uninitialized variables captured as firstprivate.
- Study notes:
  - `const S3`/`const S3[5]` specifically test that firstprivate requires a viable copy from `const` source.
  - `firstprivate(i)` on the loop variable is split into two cases: legal when `j` is the induction variable, illegal when `i` itself is the associated loop variable.
  - `firstprivate(S2::S2s)` and `firstprivate(S2::S2sc)` show that static data members are acceptable value designators here.

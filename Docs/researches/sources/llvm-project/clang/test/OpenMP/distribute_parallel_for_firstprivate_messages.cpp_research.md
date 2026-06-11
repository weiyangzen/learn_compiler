# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_firstprivate_messages.cpp

Source group: `group-005853-8f99d04f8d08`
Grouped report: `Docs/researches/groups/group-005853-8f99d04f8d08_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_firstprivate_messages.cpp`
Purpose: diagnostics test for `firstprivate(...)` on `distribute parallel for`, covering parsing, variable eligibility, copy-constructor accessibility, threadprivate conflicts, interaction with other clauses, and mapping warnings for non-trivially-copyable types.

Important symbols/configuration:
- `xxx(int)` specifically checks uninitialized-variable warning when used in `firstprivate`.
- Type set:
  - `S1` incomplete type.
  - `S2`/`S3` copyable but non-trivially-copyable, used for warnings.
  - `S4`/`S5` private copy constructors, used for hard errors.
  - `S6` private default constructor but public copy constructor, used in `lastprivate`+`firstprivate` conflict coverage.
- `h` and namespace `A::x`/`B::x` are `threadprivate`.
- `foomain<I,C>` mirrors `main` to ensure template-instantiated diagnostics.

Dependencies/integration role:
- Verifies parser recovery for malformed `firstprivate` and malformed `allocate(...)` clauses on the same directive.
- Checks semantic rules: names only, no incomplete types, no threadprivate/thread-local variables, no loop iteration variables, and conflicts with `private`/`lastprivate`.
- Warnings about non-trivially-copyable types reflect target-mapping concerns for offload regions.

Risks:
- Combines many rule classes in one file; note counts and wording are easy to disturb.
- Some expectations rely on C++ copy-constructor accessibility and triviality traits, so language semantic changes can ripple into OpenMP diagnostics.

Study notes:
- `firstprivate` on this directive implies both capture semantics and offload mapping concerns.
- The file distinguishes legal cases (`const int`, arrays, statics, references in some contexts) from rejected ones via direct side-by-side examples.
- Good reference for clause-conflict precedence and predetermined-private loop index behavior.

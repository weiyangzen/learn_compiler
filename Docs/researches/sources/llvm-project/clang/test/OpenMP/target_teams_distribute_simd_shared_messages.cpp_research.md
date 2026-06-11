# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_shared_messages.cpp

Source group: `group-005969-99da4dd253fb`
Grouped report: `Docs/researches/groups/group-005969-99da4dd253fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_shared_messages.cpp`
- Purpose: semantic test for `shared(...)` handling on `target teams distribute simd`.
- Important symbols/configuration: `main()` covers malformed shared clauses, invalid expressions, incomplete types, arrays, const objects, constructors, threadprivate variables, and conflicts with `private`/`firstprivate`.
- Dependencies: uses `-verify`, threadprivate declarations (`h`, `A::x`/`B::x`), and representative class/global declarations to drive Sema paths.
- Integration role: checks that `shared` accepts ordinary variables and rejects non-variables, threadprivate storage, and variables already classified by incompatible data-sharing clauses.
- Risks: lighter than the reduction test, but still sensitive to exact sharing-classification wording. Some accepted cases (`a, b, c, d, f`, arrays, refs) are important baselines and could regress quietly if only negative tests were kept.
- Study notes: this file is mostly about data-sharing attribute conflict resolution, not target offload mapping. The `shared(j)` case is a useful reminder that references are allowed as named variables when they satisfy clause rules.

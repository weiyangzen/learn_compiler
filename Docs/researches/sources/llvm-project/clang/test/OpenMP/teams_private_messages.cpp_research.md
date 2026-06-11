# Research: sources/llvm-project/clang/test/OpenMP/teams_private_messages.cpp

Source group: `group-006016-eea58376ccb3`
Grouped report: `Docs/researches/groups/group-006016-eea58376ccb3_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_private_messages.cpp`
- Purpose: semantic diagnostics for `private(...)` on `teams`, covering syntax, invalid list items, constness, incomplete types, threadprivate variables, shared/firstprivate conflicts, and constructor accessibility.
- Important symbols/config: `S1`–`S5`, `threadvar`, namespace-threadprivate `A::x`/`B::x`, and `omp_default_mem_alloc` for malformed `allocate(...)` parsing mixed with `private`.
- Dependencies/integration: uses verifier-driven diagnostics only; tests interaction between teams clause classification and C++ type system rules such as private default constructors and reference variables.
- Risks/study notes: the most instructive cases are const objects with/without mutable fields, incomplete externs, `threadprivate` rejection, and conflict detection when the same variable appears in `shared`, `firstprivate`, and `private`.

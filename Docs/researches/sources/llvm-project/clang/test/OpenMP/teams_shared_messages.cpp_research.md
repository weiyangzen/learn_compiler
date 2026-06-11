# Research: sources/llvm-project/clang/test/OpenMP/teams_shared_messages.cpp

Source group: `group-006016-eea58376ccb3`
Grouped report: `Docs/researches/groups/group-006016-eea58376ccb3_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_shared_messages.cpp`
- Purpose: semantic diagnostics for `shared(...)` on `teams`, mainly syntax, invalid variables, incomplete types, threadprivate rejection, and conflicts with `private`/`firstprivate`.
- Important symbols/config: `S1`–`S5`, const objects/arrays, reference `j`, threadprivate global `h`, namespace alias `B::x`; positive cases include ordinary locals, const arrays, and class objects.
- Dependencies/integration: verifier-only test ensuring teams data-sharing rules are distinct from other clauses and correctly interact with C++ references and threadprivate declarations.
- Risks/study notes: compared with `private`, `shared` allows const objects and arrays, so the main edge cases are incomplete types, thread-local storage, and duplicate/conflicting clause state.

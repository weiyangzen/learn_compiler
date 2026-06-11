# Research: sources/llvm-project/clang/test/Modules/wildcard-submodule-exports.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/wildcard-submodule-exports.cpp`
- Purpose: tests wildcard submodule exports and which declarations become visible when importing particular submodules.
- Important symbols/configuration: after `@import C.One`, `A1` and `C1` are visible but `B1` is not; `@import C.Two` exposes `A2`, `B2`, `C2`; `@import B.One` exposes `B1`.
- Dependencies/integration: depends on `Inputs/wildcard-submodule-exports`.
- Risks/study notes: useful for understanding export graph behavior rather than textual inclusion; visibility is intentionally asymmetric across the imported submodules.

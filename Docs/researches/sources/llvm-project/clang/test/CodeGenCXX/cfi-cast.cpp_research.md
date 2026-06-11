# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-cast.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-cast.cpp`
- Purpose: tests CFI instrumentation for derived casts and unrelated casts, with strictness-sensitive metadata selection.
- Key pieces: hierarchy `A/B/C`, derived-cast functions `abp/abr/abrr`, unrelated-cast functions `vbp/vbr/vbrr`, and non-strict vs strict `vcp/bcp/bcp_call`.
- Integration / risks / study notes: verifies `llvm.type.test` metadata names and trap CFGs; key study point is that non-strict unrelated-cast checks may target a layout-compatible base type rather than the exact destination type.

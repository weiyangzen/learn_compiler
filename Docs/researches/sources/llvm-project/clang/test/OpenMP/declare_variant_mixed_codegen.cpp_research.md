# Research: sources/llvm-project/clang/test/OpenMP/declare_variant_mixed_codegen.cpp

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_variant_mixed_codegen.cpp`
- Purpose: mixed selector codegen in C++ combining `implementation={vendor(llvm)}` and `device={kind(...)}` with scoring and linkage cases.
- Important symbols/config: same family as other variant codegen files: `bar`, `baz`, `call`, `stat_*`, method variants, `prio_`, `prio1_`, `fn_linkage*`, `fn2`, and templated `stat_unused_T`.
- Dependencies/integration: host/PCH-only IR checks via returned constants; tests overlapping selector sets, higher score wins, and unused internal variants need not be emitted.
- Risks/study notes: good reference for combined-selector matching and emission pruning; `stat_unused_no_emit` demonstrates a non-selected variant may stay unmaterialized.

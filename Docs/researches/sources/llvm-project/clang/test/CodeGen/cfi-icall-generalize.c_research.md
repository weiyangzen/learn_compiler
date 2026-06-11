# Research: sources/llvm-project/clang/test/CodeGen/cfi-icall-generalize.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-generalize.c`
- Purpose: validates pointer-type generalization for indirect-call CFI.
- Important symbols/configuration: compares plain `cfi-icall` trap mode against `-fsanitize-cfi-icall-generalize-pointers`; functions `f`, `g`, and `uni`, plus a `transparent_union`.
- Dependencies/integration: checks both function definition `!type` metadata and call-site `llvm.type.test` metadata strings, showing conversion from concrete pointer spellings to generalized `Pv`/`PKv` encodings.
- Risks/study notes: the study point is how type identity becomes less specific for cross-language compatibility; transparent unions participate in the generalized signature as well.

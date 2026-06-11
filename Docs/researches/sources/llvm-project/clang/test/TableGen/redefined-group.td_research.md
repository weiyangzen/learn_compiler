# Research: sources/llvm-project/clang/test/TableGen/redefined-group.td

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/TableGen/redefined-group.td`
Purpose: negative test for duplicate diagnostic-group definition detection. It mixes named, unnamed, and implicitly created `DiagGroup<"...">` references and checks exact duplicate notes. Study note: this file documents how implicit `InGroup<DiagGroup<...>>` creation participates in conflict reporting.

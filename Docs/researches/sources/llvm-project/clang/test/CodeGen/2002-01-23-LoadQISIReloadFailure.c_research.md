# Research: sources/llvm-project/clang/test/CodeGen/2002-01-23-LoadQISIReloadFailure.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-01-23-LoadQISIReloadFailure.c`
Purpose: very old codegen smoke regression for a reload failure. Key code is `w_cnt += *pp;` with uninitialized locals; integration is just `-emit-llvm` no-check compile success; risk is only backend/frontend crash reintroduction.

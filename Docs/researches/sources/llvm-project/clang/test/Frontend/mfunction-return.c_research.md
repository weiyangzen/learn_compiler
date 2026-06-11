# Research: sources/llvm-project/clang/test/Frontend/mfunction-return.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/mfunction-return.c`
Purpose: validates accepted and rejected `-mfunction-return=` modes. Important constraints are target gating and `-mcmodel=large`; study note is that this is option-policy coverage, not codegen inspection.

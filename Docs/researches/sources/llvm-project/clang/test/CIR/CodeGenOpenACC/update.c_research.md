# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/update.c

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/update.c`
Purpose: large coverage test for OpenACC `update` lowering for `device`, `host`, and `self` data movement, with waits, async, `if_present`, and device-type specialization. Important symbols: `acc_update`, operands `parmVar` and `ptrParmVar`; checks show `acc.update_device`, `acc.getdeviceptr`, `acc.update`, and follow-up `acc.update_host`. Dependencies/integration: exercises sequencing between regionless directive ops and companion data transfer ops in CIR ACC dialect. Risks/study notes: ordering matters, especially reverse-order host updates and consistent propagation of `dataClause`/`structured=false`.

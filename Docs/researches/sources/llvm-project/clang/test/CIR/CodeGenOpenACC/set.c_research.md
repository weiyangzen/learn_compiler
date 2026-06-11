# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/set.c

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/set.c`
Purpose: verifies lowering of the OpenACC standalone `set` directive. Important symbols: `acc_set`; checks cover `device_type`, `default_async`, `device_num`, and `if`, including expression conversion to CIR/LLVM scalar types. Dependencies/integration: standalone directive path rather than structured region emission. Risks/study notes: small but important because `set` has no body and relies entirely on correct directive op assembly.

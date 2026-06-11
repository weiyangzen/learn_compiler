# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/shutdown.c

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/shutdown.c`
Purpose: tests OpenACC `shutdown` directive emission with device filtering and optional `if`/`device_num`. Important symbols: `acc_shutdown`; checks normalize case-insensitive device names and emit `acc.shutdown` attributes. Dependencies/integration: standalone directive lowering plus boolean/int clause conversion. Risks/study notes: case-folding of device names is explicitly under test here.

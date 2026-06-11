# Research: sources/llvm-project/clang/test/Driver/mips-abicalls-warning.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mips-abicalls-warning.c`
Purpose: warning tests for ignored `-fno-pic`/`-fno-pie` with implicit or explicit `-mabicalls` under N64, plus ignored `-mlong-calls` with implicit/explicit `-mabicalls`. Integration role: documents where the driver degrades to warnings rather than hard errors on MIPS ABI conflicts. Risk: distinction between “implicit usage of -mabicalls” and explicit `-mabicalls` is intentionally preserved in diagnostics.

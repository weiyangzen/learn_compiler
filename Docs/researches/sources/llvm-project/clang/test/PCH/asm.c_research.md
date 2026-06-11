# Research: sources/llvm-project/clang/test/PCH/asm.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/asm.c`
Purpose: consumer for `asm.h`, verifying inline assembly constructs remain usable through PCH. Important symbols are `call_f()` and `call_clobbers()`. Dependencies/integration: inline asm parsing stored in PCH, x86 target required. Risk/study note: functionality lives in the header fixture; this TU just forces deserialization/use.

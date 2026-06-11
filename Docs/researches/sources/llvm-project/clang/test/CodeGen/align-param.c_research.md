# Research: sources/llvm-project/clang/test/CodeGen/align-param.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/align-param.c`
Purpose: ensures parameter allocas get ABI-preferred alignment and explicit aligned attributes are honored. Important symbols/config: `test(long long x)` expecting `alloca i64, align 8`, and `test2(struct X x __attribute((aligned(16))))`; integration is prologue stack-slot creation for formal parameters. Risks/study notes: parameter spill slots are easy to under-align on 32-bit targets.

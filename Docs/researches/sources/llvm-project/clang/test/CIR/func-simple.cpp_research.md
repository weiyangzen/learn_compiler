# Research: sources/llvm-project/clang/test/CIR/func-simple.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/func-simple.cpp`
Purpose: direct CIR emission counterpart to the LLVM lowering simple-function tests. Important symbols: same function set plus `floatfunc` and `doublefunc`; checks show CIR types (`!s32i`, `!u64i`, `!cir.bool`, `!cir.float`) and explicit return-slot patterns. Dependencies/integration: validates frontend CIR generation before lowering. Risks/study notes: `scopes()` ends in `cir.trap` after an early `cir.return`, revealing current unreachable modeling in CIR.

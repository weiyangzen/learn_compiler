# Research: sources/llvm-project/clang/test/CodeGen/Mips/musttail.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/Mips/musttail.c`
Purpose: baseline MIPS `musttail` rejection test; `call_local` and `call_external` are compiled both for normal MIPS and `+mips16`, checking the generic “outside the current linkage unit” failure and the MIPS16 ABI-specific “does not support tail calls” failure; integration role is locking diagnostic precedence for target/ABI constraints; risk/study note: even the `static` callee case is rejected here, so this file is asserting the general frontend rule under these compile modes rather than a broad musttail success path.

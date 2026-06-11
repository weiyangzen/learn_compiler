# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/intrinsic-la64.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/intrinsic-la64.c`
- Purpose: positive LA64 lowering coverage for the 64-bit LoongArch builtin surface, including CRC/CRCC, 64-bit CSR/IOCSR ops, assertions, TLB-related ops, and time reads.
- Important symbols/integration: same alias-vs-builtin dual coverage pattern as LA32, plus LA64-only intrinsics `cacop.d`, `crc/crcc *.d.w`, `csrrd/csrwr/csrxchg.d`, `iocsrrd/iocsrwr.d`, `asrtle_d`, `asrtgt_d`, `lddir_d`, `ldpte_d`, and `__rdtime_d()` inline asm. Study note: this file is a direct map from builtin API to LLVM intrinsic namespace; if adding/removing target features, compare it with `intrinsic-la64-error.c` to keep gating and lowering aligned.

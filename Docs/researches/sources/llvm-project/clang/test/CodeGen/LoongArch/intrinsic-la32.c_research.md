# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/intrinsic-la32.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/intrinsic-la32.c`
- Purpose: positive lowering test for LA32 builtin/intrinsic support, checking both alias macros and `__builtin_loongarch_*` spellings.
- Important symbols/integration: barriers, syscall/break, CSR/IOCSR/CPUCFG ops, `rdtime*` inline-asm expansions, `movfcsr2gr`, `movgr2fcsr`, `cacop_w`, and exact LLVM intrinsic names. Study note: many functions intentionally discard results; the real contract is correct intrinsic selection plus operand extension/truncation.

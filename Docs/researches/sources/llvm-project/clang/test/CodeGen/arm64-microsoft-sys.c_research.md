# Research: sources/llvm-project/clang/test/CodeGen/arm64-microsoft-sys.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64-microsoft-sys.c`
Purpose: tests the Windows `__sys` intrinsic for ARM64 system instructions. Important symbols are the `ARM64_SYSINSTR` macro family and sampled opcodes like `ARM64_DC_CGDSW_EL1`, `ARM64_AT_S1E2W`, and `ARM64_TLBI_VMALLE1`; checks expect either specific asm mnemonics or `llvm.aarch64.sys` operands. Dependency is the Windows intrinsic declaration model. Integration role: preserves the frontend path from encoded constants to AArch64 system-instruction IR/asm. Risk/study note: this covers only the `op0=1`/`__sys` style encodings, so arithmetic mistakes in macro expansion are the main failure mode.

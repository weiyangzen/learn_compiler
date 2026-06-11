# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/RISCV/riscv-zksed.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/RISCV/riscv-zksed.c`
Purpose: covers RISC-V SM4 encryption/decryption helper builtins.

Important symbols/configuration: feature `+zksed`; functions `test_builtin_sm4ks` and `test_builtin_sm4ed` pass literal immediate `0` as third argument. CIR checks target intrinsic calls; LLVM expects `llvm.riscv.sm4ks` / `sm4ed` with the immediate preserved.

Dependencies/integration role: ensures multi-argument crypto builtins lower correctly, including immediate operands that matter to instruction selection.

Risks/study notes: the immediate is hardcoded, so this is not a general immediate-range test. Still useful for spotting accidental constant folding or argument reordering issues.

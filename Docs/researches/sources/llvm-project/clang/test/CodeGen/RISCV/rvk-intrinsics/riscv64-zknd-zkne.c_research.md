# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/riscv64-zknd-zkne.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/riscv64-zknd-zkne.c`
- Purpose: Shared RV64 test for AES key-schedule intrinsics available with either `+zknd` or `+zkne`.
- Important symbols: `aes64ks1i` with immediate `0`, and `aes64ks2` with two 64-bit operands.
- Dependencies/config: Same source is compiled twice, once with `+zknd` and once with `+zkne`, both checked under one prefix.
- Integration role: Captures extension-overlap behavior: some intrinsics are intentionally available from multiple crypto feature sets.
- Risks/study notes: This is a feature-availability test as much as a lowering test; if one extension stops exposing these wrappers, this file should fail.

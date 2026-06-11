# Research: sources/llvm-project/clang/test/CodeGen/arm64-arguments.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64-arguments.c`
Purpose: exhaustive DarwinPCS AArch64 ABI regression test for argument/return lowering, with both little-endian and big-endian runs and Neon enabled. Important symbols are the large matrix of `f0`-`f43`, the aligned/unaligned aggregate families `s35`-`s43`, and the variadic/HFA/HVA probes like `test_hfa`, `test_hva`, `t1`-`t3`; the key configuration is `-target-abi darwinpcs`, `+neon`, and BE-vs-LE `FileCheck` prefixes. Dependencies are `arm_neon.h`, builtin varargs, `_Complex`, vector attributes, and LLVM ABI coercion forms (`i64`, `i128`, `[2 x i64]`, indirect `ptr`, `sret`). Integration role: this file is effectively a contract for Clang’s AArch64 ABI classifier, especially direct vs indirect passing, homogeneous aggregate recognition, endian-sensitive coercion, stack slot consumption, and “do not split across regs/stack” behavior. Main risks/study notes: thresholds are subtle (`<=16` bytes direct in many cases, large vectors indirect), empty/bitfield members affect classification, BE cases often round to `i64`, and variadic HFA/HVA alignment rules are easy to regress.

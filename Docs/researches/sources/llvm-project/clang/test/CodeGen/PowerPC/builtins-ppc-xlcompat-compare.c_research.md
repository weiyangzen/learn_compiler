# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-compare.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-compare.c`
- Purpose: tests `__builtin_ppc_cmpb` lowering for 64-bit and 32-bit targets.
- Important symbols: single function `test_builtin_ppc_cmpb(long long, long long)`.
- Dependencies/config: 64-bit paths call `llvm.ppc.cmpb.i64...`; 32-bit path manually splits the `i64` into two halves and recombines two `cmpb.i32` results.
- Integration role: verifies frontend emulation strategy when the source language exposes a 64-bit operation but the target is only 32-bit.
- Risks/study notes: this is a good example of target-width adaptation entirely in IR; correctness depends on ordering of low/high recombination.

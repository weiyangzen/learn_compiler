# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-fnabs.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-fnabs.c`
- Purpose: tests scalar negative-absolute builtins.
- Important symbols: `test_fnabs` for `double` and `test_fnabss` for `float`.
- Dependencies/config: broad CPU/triple coverage from Power6 upward; checks expect `llvm.ppc.fnabs`/`llvm.ppc.fnabss`.
- Integration role: guards stable lowering of older XL scalar FP helpers across generations.
- Risks/study notes: very small file, but useful as a sanity check for PPC-specific scalar math intrinsics distinct from generic `fabs` plus `fneg`.

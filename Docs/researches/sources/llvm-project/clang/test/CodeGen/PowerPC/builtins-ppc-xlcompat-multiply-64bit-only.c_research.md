# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-multiply-64bit-only.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-multiply-64bit-only.c`
- Purpose: checks 64-bit-only high-half multiply builtins.
- Important symbols: `test_builtin_ppc_mulhd` and `test_builtin_ppc_mulhdu`.
- Dependencies/config: 64-bit Linux/AIX positive runs; 32-bit AIX must reject them.
- Integration role: enforces frontend gating and mapping to `llvm.ppc.mulhd` / `llvm.ppc.mulhdu`.
- Risks/study notes: simple file, but these operations are often overflow-sensitive, so exact intrinsic mapping matters.

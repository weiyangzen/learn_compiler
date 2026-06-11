# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-multiply.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-multiply.c`
- Purpose: tests 32-bit high-half multiply builtins.
- Important symbols: `test_builtin_ppc_mulhw`, `test_builtin_ppc_mulhwu`.
- Dependencies/config: Linux/AIX, 32/64-bit.
- Integration role: ensures signed and unsigned variants map to distinct PPC intrinsics.
- Risks/study notes: unlike the 64-bit version, no availability gating is tested here.

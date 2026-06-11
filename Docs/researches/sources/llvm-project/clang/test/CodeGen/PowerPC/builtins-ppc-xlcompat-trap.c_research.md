# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-trap.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-trap.c`
- Purpose: tests non-64-bit-exclusive trap builtins.
- Important symbols: `__builtin_ppc_tw`, `__tw`, `__builtin_ppc_trap`, `__trap`.
- Dependencies/config: Linux/AIX, 32/64-bit optimized.
- Integration role: verifies XL and builtin spellings lower to `llvm.ppc.tw` and `llvm.ppc.trap`.
- Risks/study notes: minimal file, primarily alias-equivalence plus immediate operand preservation for `tw`.

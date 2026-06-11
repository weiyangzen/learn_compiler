# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-rotate.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-rotate.c`
- Purpose: tests rotate/mask/insert builtins and higher-level rotate helpers.
- Important symbols: 64-bit `__builtin_ppc_rldimi`, 32-bit `__builtin_ppc_rlwimi`, `__builtin_ppc_rlwnm`, plus `__rotatel4`, `__rotatel8`, `__rdlam`.
- Dependencies/config: separate PPC64 and generic checks; external scalar globals provide operands.
- Integration role: verifies constant-mask immediates flow into PPC intrinsics and that plain rotate helpers use generic `llvm.fshl`.
- Risks/study notes: comments document the exact mask constants and complements; `rdlam` demonstrates rotate-then-mask lowering rather than a dedicated target intrinsic.

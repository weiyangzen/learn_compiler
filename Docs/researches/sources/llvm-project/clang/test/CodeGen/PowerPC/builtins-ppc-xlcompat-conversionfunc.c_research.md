# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-conversionfunc.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-conversionfunc.c`
- Purpose: maps XL names and `__builtin_ppc_*` names for scalar FP conversion instructions to the same LLVM PPC intrinsics.
- Important symbols: pairs like `test_fcfid`/`test_xl_fcfid`, `test_fctid`/`test_xl_fctid`, `test_fctiwz`/`test_xl_fctiwz`, etc.
- Dependencies/config: uses external `double da`; runs at `-O2` on Linux and AIX, 32/64-bit.
- Integration role: ensures aliasing between XL-compat spellings and builtin spellings stays exact.
- Risks/study notes: despite function names implying integer conversion semantics, the checked IR interface is still `double -> double` PPC intrinsic form, reflecting how these instructions encode through FP register values.

# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-LoadReseve-StoreCond-64bit-only.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-LoadReseve-StoreCond-64bit-only.c`
- Purpose: tests 64-bit-only XL-compatible reservation/store-conditional builtins `__ldarx` and `__stdcx`.
- Important symbols: `test_ldarx` expects inline asm `ldarx`; `test_stdcx` expects `llvm.ppc.stdcx`.
- Dependencies/config: 64-bit AIX/Linux triples must compile; 32-bit AIX must fail with the checked diagnostic.
- Integration role: locks down frontend gating and backend lowering for 64-bit reservation primitives.
- Risks/study notes: split between inline asm and LLVM intrinsic is important; this file checks both availability policy and emitted form.

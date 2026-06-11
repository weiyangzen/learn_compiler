# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-stfiw.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-stfiw.c`
- Purpose: checks `stfiw` builtin aliases.
- Important symbols: `test_stfiw` and `test_xl_stfiw`.
- Dependencies/config: Linux/AIX, 32/64-bit optimized.
- Integration role: ensures both builtin spellings map to `llvm.ppc.stfiw`.
- Risks/study notes: tiny alias-equivalence test; pointer parameter is `const int *`, so the builtin is modeled as a store to pointed memory despite const qualification in C source.

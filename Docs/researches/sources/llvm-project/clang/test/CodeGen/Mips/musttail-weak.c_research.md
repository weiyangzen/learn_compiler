# Research: sources/llvm-project/clang/test/CodeGen/Mips/musttail-weak.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/Mips/musttail-weak.c`
Purpose: negative test for `musttail` on weak MIPS functions; key symbols are weakly defined `weak_func` and `caller`, with an expected diagnostic that weak symbols are not safely local; integration role is protecting the compiler against generating invalid tail calls across interposable linkage; risk/study note: this only covers weak definitions, not weak declarations or other interposition forms.

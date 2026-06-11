# Research: sources/llvm-project/clang/test/CodeGen/Mips/musttail-forward-declaration.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/Mips/musttail-forward-declaration.c`
Purpose: regression test that a `[[clang::musttail]]` call may target a forward declaration later defined in the same translation unit; important symbols are `func` and `caller`, compiled under `-verify` expecting no diagnostics; integration role is enforcing semantic locality rules for MIPS tail-call validation; risk/study note: the file only covers same-TU forward declaration, not separate-TU visibility cases.

# Research: sources/llvm-project/clang/test/PCH/floating-literal.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/floating-literal.c`
Purpose: ensures floating literal semantics, especially 128-bit long double on MIPS, are serialized correctly in PCH. Important symbols are `foo = 1.0E4000L`, `bar = 1.0E300`, `wibble = 1.0E40`, with AST-print checks. Dependencies/integration: target-specific APFloat semantics in serialized ASTs. Risk/study note: historically the reader assumed PPC semantics, so target dependence is the key bug class.

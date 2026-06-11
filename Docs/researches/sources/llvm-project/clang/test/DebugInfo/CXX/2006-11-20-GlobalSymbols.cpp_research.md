# Research: sources/llvm-project/clang/test/DebugInfo/CXX/2006-11-20-GlobalSymbols.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/2006-11-20-GlobalSymbols.cpp`
Purpose: regression that global symbol debug names respect explicit asm labels. Key symbol is `int foo __asm__("f\001oo");`; integration is debug-name emission matching backend symbol naming. Risk/study: escaped assembler-name handling is the point.

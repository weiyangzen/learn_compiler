# Research: sources/llvm-project/clang/test/CodeGenCXX/msabi-ctor-abstract-vbase.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/msabi-ctor-abstract-vbase.cpp`
Purpose: regression test that constructors of abstract classes do not emit dead virtual-base construction/destruction paths on MS ABI, avoiding unresolved symbol references. Key symbols are abstract `A/B/C`, concrete `D`, and ctors `C::C` and `D::D` with `may_throw()`. Dependencies/integration: exceptions enabled, MSVC constructor model without separate complete/base ctors. Risks/study notes: central rule is “abstract class constructors skip virtual-base init because they can never be most-derived”.

# Research: sources/llvm-project/clang/test/CodeGenCXX/delayed-template-parsing.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/delayed-template-parsing.cpp`
Purpose: regression for MS delayed template parsing with an explicit in-class specialization. Important symbols are `ClassScopeSpecialization::Type::Foo<0>()` and caller `call()`, checked under 32/64-bit Windows. Risk: mostly parser/sema interaction, with IR used to prove the specialized member template body was instantiated correctly.

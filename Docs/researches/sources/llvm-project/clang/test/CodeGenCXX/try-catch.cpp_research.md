# Research: sources/llvm-project/clang/test/CodeGenCXX/try-catch.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/try-catch.cpp`
Baseline Itanium try/catch codegen test that a thrown `X` references `_ZTI1X` and a thrown string literal references `_ZTIPKc`, with matching catch forms. Small file, mainly protecting RTTI selection in EH lowering.

# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-present-clause.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-present-clause.cpp`
Purpose: C++ `present` validation with templates, NTTPs, dependent section bounds, and references. Important symbols/config: `TemplUses`, `NTTP`, `Complete`, and cases like `Pointer[:Int]`, `TemplComp.PointerMember[5]`, and invalid non-reference NTTP operands. Dependencies/integration: tests delayed template diagnostics and acceptance of dependent array sections on OpenACC data clauses. Risks/study notes: helpful for spotting which dependent expressions are allowed syntactically and only resolved at instantiation.

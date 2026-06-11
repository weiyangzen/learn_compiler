# Research: sources/llvm-project/clang/test/Sema/typo-correction-no-hang.cpp

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/typo-correction-no-hang.cpp`
- Purpose: C++ counterpart for typo-correction non-hang regressions with chained member access.
- Important symbols/configuration: `rdar38642201_caller`, `Foo`, `Bar`; undeclared objects and wrong member names appear in the same chain.
- Dependencies/integration: `%clang_cc1 -verify`.
- Risks/study notes: checks that multiple related lookup failures in one expression produce stable diagnostics without recursion/path explosion.

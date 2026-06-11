# Research: sources/llvm-project/clang/test/SemaTemplate/dependent-class-member-operator.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/dependent-class-member-operator.cpp`
Purpose: regression for taking addresses of dependent class member operators.

- Configuration: `%clang_cc1 -fsyntax-only -verify`.
- Important symbols: `C1::operator()`, nonexistent `operator+`, incomplete `C2`.
- Dependencies: lookup of overloaded operator members in class templates and address-of-member expressions.
- Integration role: ensures valid operator member lookup works and invalid/incomplete cases diagnose cleanly.
- Risks: simple but touches unusual syntax `&C1<int>::operator()`.
- Study notes: this is essentially a lookup/recovery test.

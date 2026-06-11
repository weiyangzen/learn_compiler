# Research: sources/llvm-project/clang/test/CIR/CodeGen/inline-cxx-func.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/inline-cxx-func.cpp`
- Purpose: checks emission of an inline C++ member function and call generation from a user function.
- Important symbols: `S::InlineFunc`, member `Member`, `use()`.
- Dependencies/integration: verifies CIR record/member access and that `use()` emits a normal call to `_ZN1S10InlineFuncEv`; LLVM/OGCG parity is checked.
- Risks/study notes: simple but useful baseline for method emission ordering; OGCG defines the inline method after `use()`, illustrating that order is not semantically important.

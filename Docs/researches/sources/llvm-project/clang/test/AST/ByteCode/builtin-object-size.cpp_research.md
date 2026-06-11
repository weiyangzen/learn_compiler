# Research: sources/llvm-project/clang/test/AST/ByteCode/builtin-object-size.cpp

Source group: `group-005011-5e3a9dc05bfb`
Grouped report: `Docs/researches/groups/group-005011-5e3a9dc05bfb_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/builtin-object-size.cpp`
- Purpose: constexpr semantic test for `__builtin_object_size` in C++.
- Important symbols/configuration: globals/scalars/arrays, member/subobject queries, derived `B : A`, and invalid-base cases via non-constexpr calls and non-literal temporaries.
- Dependencies/integration: `-verify` only; `ref-no-diagnostics` means current interpreter should accept the ordinary success cases, while explicit invalid-base diagnostics are expected.
- Risks/study notes: small but useful semantic baseline. Shows that regular object/subobject sizes are constexpr, while expression evaluation of the builtin’s first argument still obeys normal constant-expression restrictions.

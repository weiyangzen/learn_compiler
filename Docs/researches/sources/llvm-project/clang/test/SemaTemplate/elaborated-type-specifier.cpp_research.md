# Research: sources/llvm-project/clang/test/SemaTemplate/elaborated-type-specifier.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/elaborated-type-specifier.cpp`
Purpose: exercises elaborated dependent type specifiers (`struct T::X`, `enum T::X`, `template X<int>`) in declarations and canonical equivalence. Key symbols are `PR6915::D`, `DeclOrDef`, `PR6649::foo`, and `canon::t1`-`t4`; integration is declaration parsing plus type canonicalization, with risk in dependent nested-name-specifier rejection and ambiguous overload resolution among elaborated/non-elaborated forms.

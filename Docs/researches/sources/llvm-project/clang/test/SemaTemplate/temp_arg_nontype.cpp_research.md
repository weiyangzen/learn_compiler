# Research: sources/llvm-project/clang/test/SemaTemplate/temp_arg_nontype.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_nontype.cpp`
Large pre-C++11 regression suite for non-type template arguments: expressions vs types, function pointers/references, pointers to members, overflow/truncation warnings, address canonicalization, array/object addresses, typo-correction on specialization names, partial ordering with NTTP types, dependent nested specializations, and many PR regressions. Important symbols include `A`..`A7`, `Overflow`, `SignedOverflow`, `FuncPtr0`, `enable_if_*`, `PR10766`, and numerous namespaces. Integration role is foundational NTTP semantic coverage; risks are diagnostic wording and conversion/canonicalization edge cases.

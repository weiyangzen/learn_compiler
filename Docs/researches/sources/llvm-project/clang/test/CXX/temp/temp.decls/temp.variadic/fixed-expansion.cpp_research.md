# Research: sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/fixed-expansion.cpp

Source group: `group-005099-ac3769052d48`
Grouped report: `Docs/researches/groups/group-005099-ac3769052d48_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/fixed-expansion.cpp`
Purpose: exercises expanding packs into fixed-arity templates, defaulted template arguments, deduction through defaults, and invalid alias-template / partial-specialization forms. Important namespaces are `ExpandIntoFixed`, `ExpandIntoFixedShifted`, `Deduction`, `PartialSpecialization`, `FixedAliasTemplate`, and `PR18401`; risks are mostly diagnostic correctness and edge-case matching where a pack is expanded into non-pack positions or a specialization is never more specialized than its primary.

# Research: sources/llvm-project/clang/test/Import/builtin-template/Inputs/S.cpp

Source group: `group-005827-680b3f1c2f4b`
Grouped report: `Docs/researches/groups/group-005827-680b3f1c2f4b_research.md`

## `sources/llvm-project/clang/test/Import/builtin-template/Inputs/S.cpp`
Purpose: fixture for importing builtin template declarations and aliases. Important symbols: `Seq`, `MakeSeq = __make_integer_seq`, `TypePackElement = __type_pack_element`, `TypePackDedup = Templ<__builtin_dedup_pack<...>...>`, plus helper aliases/types (`SizeT`, `X`, `SameAsX`, `TypeList`). Integration role: exercises Clang builtin template facilities in an importable source context. Risk/study note: these are Clang-specific extensions, not standard library entities.

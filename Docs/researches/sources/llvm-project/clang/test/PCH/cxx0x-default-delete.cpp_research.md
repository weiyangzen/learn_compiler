# Research: sources/llvm-project/clang/test/PCH/cxx0x-default-delete.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx0x-default-delete.cpp`
Purpose: regression for defaulted/deleted special members through PCH. Important symbols are `foo` with defaulted ctor and deleted `bar`, `baz` with deleted dtor, `quux` with private defaulted dtor, and `A` with defaulted copy ctor plus templated ctor used in triviality static_asserts. Dependencies/integration: deleted/defaulted member state, access control, and type-trait evaluation. Risk/study note: special-member properties must persist exactly or the trait assertions change.

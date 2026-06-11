# Research: sources/llvm-project/clang/test/Sema/format-strings-enum-fixed-type.cpp

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-enum-fixed-type.cpp`
C++11/ObjC/ObjC++ test that format checking uses the fixed underlying type of enums. `TestEnum`, `LongEnum`, `ShortEnum`, `ShortEnum2`, and `CharEnum` drive `%hhd/%hd/%d/%lld` cases. ABI relevance is variadic lowering of fixed-underlying enums and how diagnostics surface the underlying type.

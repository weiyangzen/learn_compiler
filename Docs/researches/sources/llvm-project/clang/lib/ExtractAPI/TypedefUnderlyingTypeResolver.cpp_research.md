# Research: sources/llvm-project/clang/lib/ExtractAPI/TypedefUnderlyingTypeResolver.cpp

Source group: `group-004907-f862407214c1`
Grouped report: `Docs/researches/groups/group-004907-f862407214c1_research.md`

## `sources/llvm-project/clang/lib/ExtractAPI/TypedefUnderlyingTypeResolver.cpp`
Resolves typedef-backed `QualType`s to the decl/USR/symbol reference that ExtractAPI should expose, preferring typedef decls when alias chains matter and falling back to type USRs for non-decl-backed types. It depends on Clang type classes, module ownership, `USRGeneration`, and `APISet::createSymbolReference`; integration role is mainly declaration-fragment and typedef modeling quality. Study notes: imported owning-module names are only available for decl-backed types, and the resolver deliberately treats typedef-to-typedef differently from typedef-to-anonymous/tag/interface cases.

# Research: sources/llvm-project/clang/test/Sema/attr-external-source-symbol-cxx.cpp

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-external-source-symbol-cxx.cpp`
Purpose: C++ template coverage for `external_source_symbol`. Important symbols are `Class<T>::testExternalSourceSymbol` and the negative `USR=T` case showing `USR` must be a string literal. Integration role: checks attribute parsing on templated member declarations and out-of-line definitions. Study note: only attribute validation is exercised; the definition itself is empty.

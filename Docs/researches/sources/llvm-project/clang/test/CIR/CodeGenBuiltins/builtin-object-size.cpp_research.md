# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-object-size.cpp

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-object-size.cpp`
- Purpose: C++-specific `__builtin_object_size` coverage, mainly around inheritance and base-subobject casts.
- Important symbols: `test1` exercises object-size reasoning across `C`, `(A*)&c`, `(B*)&c`, and corresponding `char*` casts; `test2` covers array-of-derived objects and object sizes seen through an inherited base with some `DerivedToBase` cases marked NYI.
- Dependencies/integration/risk/study notes: integration depends on C++ layout/cast semantics, not just raw offsets; the study value is in seeing where CIR already folds exact sizes and where inheritance-aware cast stripping is still incomplete.

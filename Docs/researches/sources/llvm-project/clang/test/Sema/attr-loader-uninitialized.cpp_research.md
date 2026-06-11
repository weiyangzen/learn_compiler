# Research: sources/llvm-project/clang/test/Sema/attr-loader-uninitialized.cpp

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-loader-uninitialized.cpp`
Purpose: C++ counterpart to loader-uninitialized with extra class/constructor semantics. Important symbols include wrong-subject uses on functions, locals, fields, aggregate vs value initialization (`trivial` vs `nontrivial`), redeclaration behavior, and incomplete types. Integration role: verifies the attribute is limited to global variables with no initializer and trivial default construction requirements in C++. Risks/study notes: two redeclaration tests intentionally end up as redefinitions because such declarations are definitions in C++.

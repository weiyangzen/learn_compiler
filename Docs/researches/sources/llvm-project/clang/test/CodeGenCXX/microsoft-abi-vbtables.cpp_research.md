# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vbtables.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vbtables.cpp`
Purpose: comprehensive emission test for MS virtual-base tables across many inheritance layouts, ambiguities, vbptr reuse patterns, and naming schemes. Important symbols are the `??_8...` vbtable globals in `Test1` through `Test30`, with checks primarily on integer offset arrays and mangled base-path names. Integration role: this is a structural spec for class-layout metadata used by constructors, thunks, and RTTI on Win32; risk is extremely high for layout-algorithm refactors because even name shortening and reused-vbptr decisions are covered, and study should start with `Test1/2/20/25` before the ambiguity-heavy later cases.

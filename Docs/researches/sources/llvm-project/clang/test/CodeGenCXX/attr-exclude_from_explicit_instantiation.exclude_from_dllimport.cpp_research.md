# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-exclude_from_explicit_instantiation.exclude_from_dllimport.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-exclude_from_explicit_instantiation.exclude_from_dllimport.cpp`
- Purpose: mirrors the dllexport test for `dllimport`, ensuring excluded members are emitted locally rather than imported.
- Important symbols/config: `BasicCase`, `ImportWholeTemplate`, and `Polymorphic` compare imported non-excluded members versus excluded members that remain `linkonce_odr` definitions. The comments document a key ABI split: MSVC may instantiate virtuals via constructor-triggered vtable emission; Itanium suppresses them under explicit instantiation declarations.
- Dependencies/integration: template instantiation declarations, DLL import semantics, vtable rules, and ABI-dependent implicit instantiation behavior.
- Risks: highest complexity comes from ABI divergence; this is more of a policy lock than a single-codepath test. Study note: excluded members still override import decisions, but vtable side effects differ by ABI.

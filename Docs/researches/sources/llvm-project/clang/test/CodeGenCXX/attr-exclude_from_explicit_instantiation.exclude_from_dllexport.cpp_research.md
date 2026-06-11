# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-exclude_from_explicit_instantiation.exclude_from_dllexport.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-exclude_from_explicit_instantiation.exclude_from_dllexport.cpp`
- Purpose: checks that `exclude_from_explicit_instantiation` takes precedence over `dllexport` on Windows-family targets for templates, virtuals, and non-template members.
- Important symbols/config: `BasicCase`, `ExportWholeTemplate`, and `Polymorphic` contrast exported explicit instantiations with excluded methods that should still emit locally and without `dllexport`; separate `MSC` and `GNU` prefixes cover MSVC and Itanium-on-Windows mangling/export IR.
- Dependencies/integration: combines template explicit instantiation, DLL storage class attributes, vtable emission, and excluded-member semantics.
- Risks: very ABI-sensitive, especially around vtable/export placement; negative checks use a second run because `implicit-check-not` and `-DAG` interact poorly. Good file for precedence rules: exclude beats DLL export even outside templates.

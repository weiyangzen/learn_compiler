# Research: sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-smart.h

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-smart.h`
Purpose: verifies that `_Nullable`-annotated class types used as smart-pointer-like objects do not require the ordinary pointer nullability consistency diagnostics. Important symbols are forward-declared `_Nullable Smart`, alias `using Alias = Smart`, and template `_Nullable SmartTmpl<T>`, with overloads `f2`/`f3` covering direct, aliased, and templated uses. Dependencies are just Clang’s nullability handling for class types in C++. Integration role: supports Sema tests that distinguish raw pointers from user-defined smart pointer abstractions. Risk/study note: behavior here depends on Clang treating nullability on class types as a property distinct from raw pointer nullability inference.

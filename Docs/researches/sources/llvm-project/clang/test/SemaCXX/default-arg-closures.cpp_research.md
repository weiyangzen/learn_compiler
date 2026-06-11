# Research: sources/llvm-project/clang/test/SemaCXX/default-arg-closures.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/default-arg-closures.cpp`
Purpose: tests MS ABI-specific constructor closure generation, where default arguments for constructors/copy constructors must be semantically instantiated. Key config is `-triple x86_64-windows-msvc -fms-extensions`; notable symbols are `DependentDefaultCtorArg`, `DependentDefaultCopyArg`, `ExportDefaultCtorClosure`, and cleanup-bearing default arg expressions. Integration role: guards code paths that eagerly instantiate default arguments during dllexport/throw closure formation; risk is ABI-only regressions that do not appear on Itanium.

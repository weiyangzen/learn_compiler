# Research: sources/llvm-project/clang/test/CodeGenCXX/dllexport-unique-external.cpp

Source group: `group-005785-02c364f6ea16`
Grouped report: `Docs/researches/groups/group-005785-02c364f6ea16_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-unique-external.cpp`
Purpose: ensures `dllexport` is not propagated onto template instantiations whose arguments have unique external linkage, such as local classes or anonymous-namespace classes. The calls to `ExportedClassTemplate<LocalCRTP>::func` and `ExportedClassTemplate<AnonNSCRTP>::func` must not introduce exported declarations.

Important symbols are `ExportedClassTemplate<T>`, local `LocalCRTP`, and anonymous `AnonNSCRTP`. Dependencies are MSVC and PS4/PS5 name mangling differences. Integration role: constrains attribute propagation so Windows export logic does not mis-handle non-exportable local/anonymous types. Risk/study note: comments note MSVC still exports such symbols, so Clang is intentionally choosing safer cross-target behavior here.

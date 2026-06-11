# Research: sources/llvm-project/clang/test/CodeGenCXX/dllimport-unique-external.cpp

Source group: `group-005785-02c364f6ea16`
Grouped report: `Docs/researches/groups/group-005785-02c364f6ea16_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllimport-unique-external.cpp`
Purpose: import-side counterpart to the unique-external export test, ensuring `dllimport` is not applied to template instantiations involving local or anonymous-namespace classes. Calls to `ImportedClassTemplate<LocalCRTP>::func` and `ImportedClassTemplate<AnonNSCRTP>::func` must not go through imported declarations.

Important symbols are `ImportedClassTemplate<T>`, `LocalCRTP`, and `AnonNSCRTP`. Dependencies are MSVC and PS target mangling plus Windows DLL-import attribute propagation rules. Integration role: prevents invalid import decoration on symbols that cannot have ordinary external linkage. Risk/study note: comments note MSVC still expects an external definition, so the test is about Clang IR attributes, not guaranteeing identical MSVC front-end behavior.

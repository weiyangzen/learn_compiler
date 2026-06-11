# Research: sources/llvm-project/clang/test/CodeGenCXX/dllimport-dtor-thunks.cpp

Source group: `group-005785-02c364f6ea16`
Grouped report: `Docs/researches/groups/group-005785-02c364f6ea16_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllimport-dtor-thunks.cpp`
Purpose: verifies destructor-call selection for `dllimport` classes, especially whether Clang should call base destructors directly or rely on complete-destructor thunks. `testit()` constructs three imported types and the check ensures only the virtually-derived case calls the complete destructor `_D`.

Important symbols are `ImportIntroVDtor`, `ImportOverrideVDtor`, `ImportVBaseOverrideVDtor`, and declared imported destructor entry points. Dependencies are MSVC ABI destructor variants and constructor-alias support. Integration role: guards correct imported destructor thunk selection for cleanup codegen. Risk/study note: the distinction is inheritance-shape-sensitive; regressions tend to manifest as wrong thunk kind rather than missing import decoration.

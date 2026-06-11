# Research: sources/llvm-project/clang/test/CodeGenCXX/devirtualize-ms-dtor.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/devirtualize-ms-dtor.cpp`
Purpose: MSVC-specific regression that an explicit destructor call on a `final` class devirtualizes to the complete destructor symbol, not the scalar deleting destructor. Important symbols are `Base`, `Foo final`, and `f(Foo*)`; check expects `??1Foo@@UEAA@XZ`. Integration role: important ABI nuance for MS destructor entry point selection.

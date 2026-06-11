# Research: sources/llvm-project/clang/test/CodeGenCXX/dllexport-ctor-closure-nested.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-ctor-closure-nested.cpp`
Purpose: checks emission of exported constructor-closure thunks for a nested exported class whose default argument needs an implicit destructor. Important symbols are `HasDtor`, `HasImplicitDtor1`, and `CtorClosureOuter::CtorClosureInner`; checks look for the exported `??_F...` closure and the helper dtor COMDAT. Integration role: MSVC-specific default-arg thunk/export coverage.

# Research: sources/llvm-project/clang/test/CodeGenCXX/dllexport-inherited-ctor.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-inherited-ctor.cpp`
Purpose: comprehensive Windows export test for inherited constructors via `using Base::Base`, covering exported/non-exported classes, multilevel inheritance, templates, default args, variadics, callee-cleanup blockers, `-fno-dllexport-inlines`, and constrained constructors/methods. Important symbols are `Child`, `ExportedChild`, `MLChild`, `TplChild`, `DefArgChild`, `MixedDefChild`, `AllDefChild`, `VariadicChild`, `CalleeCleanupChild`, `ConstrainedChild`, `SelectiveChild`, and `MethodChild`; checks assert exactly which inherited ctor thunks are exported per target/ABI. Study note: this file is the main reference for Clang’s policy on when inherited ctor delegation can be emitted as a dllexport-compatible thunk.

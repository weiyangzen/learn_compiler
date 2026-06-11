# Research: sources/llvm-project/clang/test/CodeGenCXX/default-arguments.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/default-arguments.cpp`
Purpose: general default-argument codegen coverage, including namespace friend defaults, constructor defaults, arrays/new[] of objects with defaulted ctor args, and merged declarations. Important symbols are `PR5484::f`, `GH113324::f`, classes `A1/A2/B/C`, and `g4`; checks emphasize temporary creation/destruction and final default argument selection across redeclarations. Risk: declaration-merging rules and cleanup order are the fragile pieces.

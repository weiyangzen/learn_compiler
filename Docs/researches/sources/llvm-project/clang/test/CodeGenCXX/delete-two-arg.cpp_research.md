# Research: sources/llvm-project/clang/test/CodeGenCXX/delete-two-arg.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/delete-two-arg.cpp`
Purpose: checks selection and size passing for two-argument `operator delete`/`delete[]`, including array cookies even when allocation is global. Important symbols are `test1::A`, `test2::A`, `test3::A/B`, and the `test` helpers; checks assert sized delete calls and cookie math. Study note: good companion to other delete tests for older sized-delete semantics.

# Research: sources/llvm-project/clang/test/CodeGenCXX/devirtualize-virtual-function-calls.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/devirtualize-virtual-function-calls.cpp`
Purpose: baseline devirtualization tests outside the `final`-heavy cases, including temporaries, named objects, explicit qualification, member pointers, pure virtual exclusions, and subobject accesses. Important symbols are `A/B/D/XD`, `fd`, namespaces `test2`..`test5`; checks compare direct member calls on known objects with preserved virtual dispatch through pointers/references. Risk: relies on precise distinction between static type knowledge and potentially-array-based pointer access.

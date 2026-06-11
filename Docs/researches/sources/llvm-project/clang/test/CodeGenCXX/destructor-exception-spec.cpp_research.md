# Research: sources/llvm-project/clang/test/CodeGenCXX/destructor-exception-spec.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/destructor-exception-spec.cpp`
Purpose: regression against crashes when emitting destructors with exception specs under differing runtime options, including `-fno-use-cxa-atexit` and MS ABI. Important symbols are anonymous-namespace `SchedulePostRATDList` and global `Scheduler`. No FileCheck; success is stable emission.

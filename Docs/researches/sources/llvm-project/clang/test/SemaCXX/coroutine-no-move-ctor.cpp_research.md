# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-no-move-ctor.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-no-move-ctor.cpp`
Purpose: proves coroutine return-object handling does not require a move constructor when the promise returns a prvalue `invoker{}` and all copy/move operations are deleted. Integration role is ensuring coroutine object construction uses the promise-returned object model correctly. Risk is false positives from over-eager move/copy checks.

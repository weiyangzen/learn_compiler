# Research: sources/llvm-project/clang/test/CodeCompletion/call.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/call.c`
C89 call-site overload/signature rendering regression for functions `f0` and `f1`, including recovery from unknown `g0` and too-many-args cases. The checks focus on which parameter is currently active in completion output rather than on C overloading.

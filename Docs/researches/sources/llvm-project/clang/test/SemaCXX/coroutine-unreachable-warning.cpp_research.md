# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-unreachable-warning.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-unreachable-warning.cpp`
Purpose: checks `-Wunreachable-code` interaction with coroutine statements after a `noreturn` call. Ordinary expressions after `abort()` should warn, while coroutine statements themselves are treated specially and some warnings attach to the declaration containing `co_await`. Integration role is CFG/unreachable diagnostics over coroutine AST forms.

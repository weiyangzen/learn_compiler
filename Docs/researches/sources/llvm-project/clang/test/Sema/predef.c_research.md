# Research: sources/llvm-project/clang/test/Sema/predef.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/predef.c`
Tests predefined function-name identifiers (`__func__`, `__FUNCTION__`, `__PRETTY_FUNCTION__`). It verifies in-function type/size behavior, rejects mutation, and warns when these identifiers are used at file scope. Integration role is predefined-expression contextual validity.

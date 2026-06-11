# Research: sources/llvm-project/clang/test/Analysis/trivial-copy-struct.cpp

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/trivial-copy-struct.cpp`
- `Purpose:` Exercises analyzer handling of trivial copies, lazy compound values, and copied subobject identity.
- `Key symbols/config:` `Node`, `List`, and `Wrapper`; `copy_on_stack`, `copy_on_heap`, `deadCode`, `ptr1`, `ptr2`, and `nestedLazyCompoundVal` use `clang_analyzer_dump/value/warnIfReached`.
- `Dependencies/integration:` Runs under `core,debug.ExprInspection` and checks that copied pointers remain symbolically equal across stack copies, heap copies, assignment, and nested aggregates.
- `Risks/study notes:` The file also guards against premature symbol garbage collection, which previously dropped constraints after copying.

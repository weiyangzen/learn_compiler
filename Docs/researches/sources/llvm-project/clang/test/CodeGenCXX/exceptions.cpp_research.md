# Research: sources/llvm-project/clang/test/CodeGenCXX/exceptions.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/exceptions.cpp`

- Purpose: comprehensive Itanium EH/new-expression regression suite covering constructor failure cleanup, placement delete matching, catch object construction, throw in destructors/function-try-blocks, array-new cleanup, and many temporary-lifetime cases.
- Important symbols/config: namespaces `test0`..`test13`; recurring checks for `operator new/delete`, cleanup activation flags, `__clang_call_terminate`, `__cxa_*`, and object destruction order.
- Dependencies/integration: central integration test for C++ EH lowering, object lifetime tracking, temporary cleanups, and allocation/deallocation pairing in CodeGen.
- Risks/study notes: dense but high-value. Best study slices are: new-expression failure cleanup (`test1`-`test4`), nested cleanup flags (`test7`), destructor function-try-block semantics (`test10`), and array-member constructor unwinding (`test11`).

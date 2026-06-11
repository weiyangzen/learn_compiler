# Research: sources/llvm-project/clang/test/SemaCXX/member-expr-static.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/member-expr-static.cpp`
- `Purpose / integration`: Confirms static member functions can decay to ordinary function pointers in C linkage contexts.
- `Key points`: `kernel_thread_start` accepts `thread_continue_t`; calls use `&_IOConfigThread::main`, casted static member pointer, and `&pure_c`. Integration role is correct treatment of static member functions as plain functions, not member-function pointers.

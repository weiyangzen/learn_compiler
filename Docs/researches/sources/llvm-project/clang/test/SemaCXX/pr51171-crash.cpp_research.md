# Research: sources/llvm-project/clang/test/SemaCXX/pr51171-crash.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/pr51171-crash.cpp`
Error-recovery regression with an enum constant named `Class` hiding `struct Class`, plus overloaded `val`/`val()`. The file ensures multiple parse/type errors are emitted even under low error limits without crashing. Integration is tag-vs-enum name lookup recovery and overloaded-function references.

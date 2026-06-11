# Research: sources/llvm-project/clang/test/SemaCXX/local-class-template-param-crash.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/local-class-template-param-crash.cpp`
- `Purpose / integration`: Crash regression for local classes inside generic lambdas capturing an enclosing non-type template parameter.
- `Key points`: `g<i>()` returns a lambda whose local `struct L` initializes `m = i`; test only requires “no diagnostics”. Study note: it guards dependent-value capture into a local class in nested template contexts.

# Research: sources/llvm-project/clang/test/CodeGenCXX/threadsafe-statics-exceptions.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/threadsafe-statics-exceptions.cpp`
Exercises local static initialization when exceptions are enabled: acquire guard, construct `X`, register destructor, release guard, and if an exception occurs during initialization, abort the guard in the landing pad. The explicit `throw Y()` keeps the EH path present. This guards against stuck guard states and malformed exception cleanup.

# Research: sources/llvm-project/clang/test/CodeGenCXX/threadsafe-statics.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/threadsafe-statics.cpp`
Direct comparison of default thread-safe statics vs `-fno-threadsafe-statics`. The guard global changes from `i64` to `i8`, and the guarded function should either call `__cxa_guard_*` or avoid those helpers entirely. It is a compact reference for the configuration switch’s IR impact.

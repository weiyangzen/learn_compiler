# Research: sources/llvm-project/clang/test/CodeGenCXX/threadsafe-statics-no-atomic.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/threadsafe-statics-no-atomic.cpp`
Thumbv6-M regression ensuring thread-safe local static initialization uses `__cxa_guard_acquire/release` directly without an atomic load fast-path. This is target-specific and useful when auditing how atomics availability influences guard lowering.

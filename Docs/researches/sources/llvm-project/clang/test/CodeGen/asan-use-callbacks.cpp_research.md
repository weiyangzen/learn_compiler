# Research: sources/llvm-project/clang/test/CodeGen/asan-use-callbacks.cpp

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asan-use-callbacks.cpp`
Purpose: checks outlined-vs-inline ASan instrumentation for a simple load. Important symbol is `deref`; config is `-fsanitize-address-outline-instrumentation`. Integration role is sanitizer instrumentation style selection; risk is failing to emit callback helpers like `__asan_load4` when outlining is requested.

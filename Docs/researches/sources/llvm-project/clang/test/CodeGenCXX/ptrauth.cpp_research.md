# Research: sources/llvm-project/clang/test/CodeGenCXX/ptrauth.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth.cpp`
Minimal ptrauth-calls test: `g()` calls through a function reference and `std::terminate` is checked for the `"ptrauth-calls"` function attribute. It depends on `-fptrauth-calls` lowering call sites and runtime-ish declarations, and its study value is showing that ordinary indirect calls and synthesized termination support both inherit ptrauth call metadata.

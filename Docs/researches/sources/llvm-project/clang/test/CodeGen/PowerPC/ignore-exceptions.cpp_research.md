# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ignore-exceptions.cpp

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ignore-exceptions.cpp`
This verifies that `-fignore-exceptions` suppresses normal EH IR even when the source contains `try`/`catch`. The visible symbols are a trivial destructor `A::~A()` and `f()`, and the checks assert direct `__cxa_allocate_exception`/`__cxa_throw` with no personality, `invoke`, `landingpad`, or catch handling. Integration is between frontend exception options and LLVM IR generation; the main study note is that throwing remains, but cleanup/catch structure is intentionally discarded.

# Research: sources/llvm-project/clang/test/CodeGenSPIRV/global-dtor.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSPIRV/global-dtor.cpp`
- Purpose: Regression test for global destructor registration on `spirv64-intel`.
- Important symbols/config: global `S s;`, trivial destructor, check on `__cxa_atexit` argument using `addrspacecast` from AS9 function pointer to AS4 pointer.
- Dependencies/integration/risk: Integrates C++ global lifetime codegen with SPIR-V address spaces. Small test, but it guards a high-value ABI edge around destructor callbacks.

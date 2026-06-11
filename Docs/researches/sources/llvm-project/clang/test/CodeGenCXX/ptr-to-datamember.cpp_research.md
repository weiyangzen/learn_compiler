# Research: sources/llvm-project/clang/test/CodeGenCXX/ptr-to-datamember.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ptr-to-datamember.cpp`
Runtime-style codegen test for data-member pointers through multiple and virtual inheritance, including offsets to nested bases and aggregate member access via `F A::*`. It exercises member-pointer constants, lvalue formation, and updates through `.*` / `->*`; risk is ABI offset encoding drift.

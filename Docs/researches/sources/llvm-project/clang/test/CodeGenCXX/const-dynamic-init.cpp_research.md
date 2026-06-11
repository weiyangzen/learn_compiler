# Research: sources/llvm-project/clang/test/CodeGenCXX/const-dynamic-init.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/const-dynamic-init.cpp`
Verifies that `const` globals with dynamic initialization stay mutable in IR (`global`, not `constant`) while preserving explicit section attributes. Globals `a`..`e` are the payload; the risk is freezing a dynamically initialized object or dropping its requested section.

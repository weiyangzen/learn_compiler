# Research: sources/llvm-project/clang/test/DebugInfo/CXX/limited.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/limited.cpp`
Checks `-flimit-debug-info` class/struct emission policy: `A` is fully described because it is copy-constructed, while `B` and `C` remain forward declarations under pointer/function-pointer-only use. The integration surface is limited debug-info pruning in Clang IR generation; risk is accidental promotion or over-pruning of types when uses become more value-like, and the `new A(*x)` versus pointer-only `B`/`C` patterns are the key contrast.

# Research: sources/llvm-project/clang/test/Modules/cxx20-import-diagnostics-a.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/cxx20-import-diagnostics-a.cpp`
Purpose: large diagnostic suite for import placement/order rules in C++20 module/interface/implementation units. Role: enforces “imports immediately follow module declaration” and no self-imports, while permitting imports in the global module fragment. Risk: split examples intentionally mix valid and invalid orderings.

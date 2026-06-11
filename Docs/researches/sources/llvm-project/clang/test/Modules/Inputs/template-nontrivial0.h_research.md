# Research: sources/llvm-project/clang/test/Modules/Inputs/template-nontrivial0.h

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/template-nontrivial0.h`
Purpose: defines non-trivial class template `Class0<T>`, Objective-C-bearing `S0`, and factory `returnNonTrivial`. Role: baseline module for non-trivial template member ABI/import tests. Risk: uses `id`, so depends on ObjC type context.

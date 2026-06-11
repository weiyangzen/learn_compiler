# Research: sources/llvm-project/clang/test/CodeGenCXX/virtual-function-attrs.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-function-attrs.cpp`
This file checks emitted attributes and calling conventions on virtual members and destructors. `A::f` is defined, `g` and dtor variants are declared, and FileCheck confirms `unnamed_addr` plus target-specific member-function calling convention consistency. Integration role is ABI surface consistency for virtual member declarations.

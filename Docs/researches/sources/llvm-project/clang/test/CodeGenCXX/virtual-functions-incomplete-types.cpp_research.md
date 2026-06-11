# Research: sources/llvm-project/clang/test/CodeGenCXX/virtual-functions-incomplete-types.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-functions-incomplete-types.cpp`
Purpose: ensure virtual functions involving incomplete return types can still be declared/emitted correctly. `B::g()` returns incomplete `A` and remains only declared, while `D::g()` returns `C` after `C` becomes complete. Risk is premature codegen assumptions about return type completeness.

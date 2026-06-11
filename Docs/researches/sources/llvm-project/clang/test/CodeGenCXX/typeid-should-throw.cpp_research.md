# Research: sources/llvm-project/clang/test/CodeGenCXX/typeid-should-throw.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/typeid-should-throw.cpp`
This file validates null-check insertion for `typeid` of glvalues that can trigger `bad_typeid`. Functions `f1`-`f15` cover comma, conditional, GNU `?:`, casts, array indexing, volatile pointers, and cases that should not check (`f13`-`f15`). It is a good map of expression forms that preserve or lose the “potentially null polymorphic glvalue” property.

# Research: sources/llvm-project/clang/test/Sema/builtin-loongarch-check-target-feature.cpp

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-loongarch-check-target-feature.cpp`
Purpose: checks that LoongArch LSX builtins require appropriate target features. Global initializers `foo` and `bar` use LSX/frecipe builtins without enabling features, expecting errors. Integration role: front-end target-feature gating for architecture builtins.

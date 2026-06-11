# Research: sources/llvm-project/clang/test/Modules/relocatable-modules.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/relocatable-modules.cpp`
Purpose: verifies header units and named modules can record input/import paths as absolute or relative depending on `-fmodule-file-home-is-cwd`, and remain introspectable. Important artifacts are `hu-01.pcm`, `hu-02-abs/rel.pcm`, `a-abs/rel.pcm`, and checks via `-module-file-info` and `llvm-bcanalyzer`. Integration role is relocatable PCM metadata.

# Research: sources/llvm-project/clang/test/Modules/relative-import-path.c

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/relative-import-path.c`
Purpose: verifies remark paths for building/importing modules are rooted in the working directory/module cache even when headers are found via relative include paths. Important behavior is the `-Rmodule-build` / `-Rmodule-import` sequence for modules `A`, `B`, `C`. Integration role is deterministic path spelling in diagnostics and cache imports.

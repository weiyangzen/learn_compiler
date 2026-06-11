# Research: sources/llvm-project/clang/test/Modules/relative-module-cache.c

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/relative-module-cache.c`
Purpose: checks that the same module cache directory spelled absolute, relative to CWD, or relative to `-working-directory` is treated consistently. Important structure is module chain `a -> b -> c -> d -> e` built across four TUs. Integration role is normalizing cache-path handling so IMPORT records stay compatible.

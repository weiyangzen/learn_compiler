# Research: sources/llvm-project/clang/test/Sema/warn-missing-variable-declarations.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-missing-variable-declarations.c`
Checks `-Wmissing-variable-declarations` on file-scope non-`static` variables lacking prior `extern` declarations. It covers plain vars, initialized redeclarations, anonymous-struct objects, and a valid `extern`-before-definition path. The warning model mirrors missing-prototype behavior but for globals, with notes suggesting `static`.

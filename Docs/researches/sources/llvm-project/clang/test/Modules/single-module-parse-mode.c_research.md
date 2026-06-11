# Research: sources/llvm-project/clang/test/Modules/single-module-parse-mode.c

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/single-module-parse-mode.c`
Purpose: tests `-fmodules-single-module-parse-mode`, where only the named module’s own headers and non-modular includes are parsed, not imported modules. Important files are module `A`, module `B`, headers `B1.h`, `B2.h`, `T.h`, and preprocessor branches proving undefined macros do not spuriously enter branches. Integration role is fast/isolated module parsing semantics.

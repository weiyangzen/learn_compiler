# Research: sources/llvm-project/clang/test/Frontend/absolute-paths.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/absolute-paths.c`
Purpose: tests absolute-vs-relative path rendering for includes and line directives. Symbols/config: includes `absolute-paths-import.h` and `absolute-paths.h`, synthetic `#line 123 "non-existant.c"`. Deps/integration: diagnostic path formatting. Risks/study: existing-but-included files and fake filenames should be treated differently.

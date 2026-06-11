# Research: sources/llvm-project/clang/test/SemaCXX/warn-missing-prototypes.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-missing-prototypes.cpp`
Purpose: validates `-Wmissing-prototypes` and its fix-it to add `static` when a function lacks a prior prototype. It covers namespaces, anonymous namespaces, methods, inline/template/friend/deleted functions, `extern` definitions, and internal-linkage parameters; integration is linkage/prototype classification and fix-it suppression when `extern` makes insertion invalid.

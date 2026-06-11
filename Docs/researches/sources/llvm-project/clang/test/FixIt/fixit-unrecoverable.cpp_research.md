# Research: sources/llvm-project/clang/test/FixIt/fixit-unrecoverable.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-unrecoverable.cpp`
Purpose: same unrecoverable-typo pattern for C++. Symbols/config: `static_cst`, `zoobar` vs `Foobar`/`Goobar`. Deps/integration: typo engine in templates and declarations. Risks/study: keeps hard failures visible even when suggestions exist.

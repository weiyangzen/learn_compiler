# Research: sources/llvm-project/clang/test/Modules/merge-decl-order.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-decl-order.cpp`
Purpose/role: ensures merged redeclaration chains preserve declaration order needed for name lookup. Important symbols/configuration: includes `b.h` and uses `N::foo *use;`, with comment explaining invisible friend declarations would otherwise dominate lookup. Dependencies/integration: `%S/Inputs/merge-decl-order`. Risks/study notes: declaration ordering within merged chains is semantically observable.

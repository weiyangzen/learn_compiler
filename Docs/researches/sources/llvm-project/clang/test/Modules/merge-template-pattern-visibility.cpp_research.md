# Research: sources/llvm-project/clang/test/Modules/merge-template-pattern-visibility.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-template-pattern-visibility.cpp`
Purpose/role: checks that matching template patterns from two separately built modules merge without visibility errors when used through imported headers. Important symbols/configuration: builds PCMs `X` and `Y`, includes `b.h` and `d.h`, then uses `CrossModuleMerge::B<int>` and calls `CrossModuleMerge::C(0)`. Dependencies/integration: `%S/Inputs/merge-template-pattern-visibility/module.modulemap`. Risks/study notes: positive counterpart to the two “visibility error” tests.

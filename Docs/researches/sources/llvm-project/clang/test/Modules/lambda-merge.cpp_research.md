# Research: sources/llvm-project/clang/test/Modules/lambda-merge.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/lambda-merge.cpp`
Purpose/role: checks lambda merging across separately built synthetic modules and under the new constant interpreter. Important symbols/configuration: modules `A` and `B` each define `f`, `g`, `f2`, `g2`; importing both allows `use_g()` and `static_assert(g2()() == 0)`. Dependencies/integration: fully self-contained via `#pragma clang module build`. Risks/study notes: this covers ODR-like identity for closure types produced from matching module code.

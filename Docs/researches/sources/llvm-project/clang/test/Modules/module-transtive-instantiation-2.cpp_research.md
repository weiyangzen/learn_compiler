# Research: sources/llvm-project/clang/test/Modules/module-transtive-instantiation-2.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/module-transtive-instantiation-2.cpp`
Purpose/role: checks transitive template use through named modules still requires importing the original defining module when needed. Important symbols/configuration: imports `bar`, then attempts `G<int> g;` and `g();`, expecting “declaration of 'G' must be imported from module 'Templ'”. Dependencies/integration: prebuilt `Templ.pcm` and `bar.pcm` from `%S/Inputs/module-transtive-instantiation`. Risks/study notes: importing a module that uses a template is not equivalent to importing the template’s defining module for all later uses.

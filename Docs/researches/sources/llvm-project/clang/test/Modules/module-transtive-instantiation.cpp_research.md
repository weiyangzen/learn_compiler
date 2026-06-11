# Research: sources/llvm-project/clang/test/Modules/module-transtive-instantiation.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/module-transtive-instantiation.cpp`
Purpose/role: positive counterpart showing a use routed through an exported function template in another module works without direct import of the template-defining module. Important symbols/configuration: imports `bar` and returns `bar<int>()`. Dependencies/integration: same prebuilt `Templ` / `bar` interfaces as the `-2` test. Risks/study notes: contrast clarifies when transitive module exposure is sufficient.

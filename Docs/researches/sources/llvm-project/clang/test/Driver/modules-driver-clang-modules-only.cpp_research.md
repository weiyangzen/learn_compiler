# Research: sources/llvm-project/clang/test/Driver/modules-driver-clang-modules-only.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/modules-driver-clang-modules-only.cpp`
- Purpose: validates `-fmodules-driver` for a pure Clang-modules dependency graph.
- Important symbols/configuration: modulemap defines `root`, `direct1`, `direct2`, `transitive1`, `transitive2`; checks import remarks and topologically sorted `-emit-module` cc1 invocations with explicit `-fmodule-file=` edges.
- Dependencies/integration: uses missing include guards intentionally to make the modules path materially different from textual inclusion.
- Risks/study notes: good example of how the driver eliminates implicit module builds and emits an explicit build DAG.

# Research: sources/llvm-project/clang/test/Driver/modules-driver-dep-graph-stdlib-modules.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/modules-driver-dep-graph-stdlib-modules.cpp`
- Purpose: tests on-demand discovery of standard-library module manifests and inclusion of system modules in the dependency graph.
- Important symbols/configuration: fake `libc++.modules.json` marks `std`, `std.compat`, `core`, `unused` as `"is-std-library": true`; graph should include only modules actually imported, including `std -> std.compat`.
- Dependencies/integration: requires fake runtime libs so Clang can discover the manifest relative to libc++; uses `-resource-dir` to point discovery at the synthetic tree.
- Risks/study notes: proves system modules are scanned lazily. `unused` staying absent is the key regression check.

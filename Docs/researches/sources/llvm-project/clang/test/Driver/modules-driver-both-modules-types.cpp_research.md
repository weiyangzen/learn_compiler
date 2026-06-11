# Research: sources/llvm-project/clang/test/Driver/modules-driver-both-modules-types.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/modules-driver-both-modules-types.cpp`
- Purpose: integration test for `-fmodules-driver` when both Clang modules and standard C++20 named modules participate in one build graph.
- Important symbols/configuration: `root` is a Clang module from `module.modulemap`; `A`, `A:part1`, and `A:part1_impl` are C++ modules. Checks both dependency remarks and final `-cc1` scheduling with explicit `-fmodule-file=` edges and `-fno-implicit-modules`.
- Dependencies/integration: exercises the driver’s dependency scan, graph construction, and explicit build ordering across two module systems.
- Risks/study notes: comment notes unsupported direction: importing a standard C++20 module into a Clang module. This file is about the supported mixed direction only.

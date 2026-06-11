# Research: sources/llvm-project/clang/test/Driver/modules-driver-cxx-modules-only.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/modules-driver-cxx-modules-only.cpp`
- Purpose: validates `-fmodules-driver` for standard C++20 modules only.
- Important symbols/configuration: named modules `A`, `A:part1`, `A:part1_impl`, `B`; checks remarks and cc1 command ordering. `A` imports both `A:part1` and `B`, and `main` imports `A` and `B`.
- Dependencies/integration: exercises named-module dependency scanning without Clang modulemaps.
- Risks/study notes: shows that implementation units (`A-part1-impl.cppm`) still get explicit module outputs and edges in the driver pipeline.

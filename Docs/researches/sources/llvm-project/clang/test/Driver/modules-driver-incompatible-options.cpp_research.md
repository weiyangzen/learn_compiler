# Research: sources/llvm-project/clang/test/Driver/modules-driver-incompatible-options.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/modules-driver-incompatible-options.cpp`
- Purpose: tests a hard incompatibility diagnostic.
- Important configuration: `-fmodules-driver` with `-fno-modules-reduced-bmi` must error.
- Dependencies/integration: option conflict is checked at driver level.
- Risks/study notes: useful marker for current feature limitations in the modules driver.

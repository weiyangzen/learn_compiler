# Research: sources/llvm-project/clang/test/Driver/omit-rtti-component-without-no-rtti.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/omit-rtti-component-without-no-rtti.cpp`
- Purpose: enforces that experimental omit-vtable-RTTI mode is only legal when RTTI is disabled.
- Important configuration: any final `-frtti` with the experimental positive flag errors; negative override clears the error.
- Dependencies/integration: frontend option validation through the driver.
- Risks/study notes: typo in diagnostic text (`call only be used`) is part of the checked output.

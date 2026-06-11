# Research: sources/llvm-project/clang/test/Driver/cl-pch-showincludes.cpp

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/cl-pch-showincludes.cpp`
- Purpose: tests `/showIncludes` output with PCH creation/use and forced includes.
- Key coverage: header print set differs for `/Yc`, `/Yu`, and plain `/FI`; extra `/FI` before/after the PCH header is also filtered differently.
- Dependencies/integration: depends on `Inputs/header*.h` and exact whitespace in include-trace output.
- Risks/study notes: this pins subtle filtering behavior that users often consume in build tools.

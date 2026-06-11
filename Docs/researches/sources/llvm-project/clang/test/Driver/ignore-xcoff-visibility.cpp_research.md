# Research: sources/llvm-project/clang/test/Driver/ignore-xcoff-visibility.cpp

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/ignore-xcoff-visibility.cpp`
Purpose: verifies `-mignore-xcoff-visibility` is accepted for AIX/XCOFF and rejected on non-AIX PowerPC Linux. The important symbols are `CHECK`/`ERROR` prefixes against `-###` driver output; dependency is target-specific option validation in the driver. Risk: string-matched diagnostics are brittle if wording changes.

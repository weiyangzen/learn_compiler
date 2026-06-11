# Research: sources/llvm-project/clang/test/Driver/fcs-profile-generate.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/fcs-profile-generate.c`
Purpose: validates context-sensitive profile generation option `-fcs-profile-generate`, its interaction with `-fprofile-use`, optional output dir, degradation mode without profile use, and conflict with `-fprofile-generate`. Role: profile instrumentation mode selection contract. Risk: mutually exclusive instrumentation modes.

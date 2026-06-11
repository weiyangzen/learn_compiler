# Research: sources/llvm-project/clang/test/SemaCXX/attr-availability.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-availability.cpp`
Purpose: availability diagnostic coverage inside constructor initializer lists on macOS 10.9 deployment. `S` initializes bases and fields using `init10()` and `init11()`, expecting warnings only for the 11.0 API. Integration role is availability checking in ctor-init contexts.

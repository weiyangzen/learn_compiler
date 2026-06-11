# Research: sources/llvm-project/clang/test/SemaCXX/assume-nothrow-exception-dtor.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/assume-nothrow-exception-dtor.cpp`
Purpose: with `-fassume-nothrow-exception-dtor`, rejects throwing objects whose destructors may throw. `B`, `B1`, `B2`, and `MoveOnly` drive cases across direct throws, derived types, and copied locals. Integration role is exception object semantic checks under a specific frontend assumption flag.

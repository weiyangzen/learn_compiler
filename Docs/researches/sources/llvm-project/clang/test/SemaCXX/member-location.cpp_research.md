# Research: sources/llvm-project/clang/test/SemaCXX/member-location.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/member-location.cpp`
- `Purpose / integration`: Very small regression ensuring diagnostics for bad member-call argument conversions have correct source locations.
- `Key points`: `A::b` calls `a(a((int*)0))`, causing `float` to feed an `int*` parameter and requiring the note to point at the parameter declaration. Its value is diagnostic location fidelity.

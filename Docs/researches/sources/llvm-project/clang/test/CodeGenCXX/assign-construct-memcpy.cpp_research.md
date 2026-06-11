# Research: sources/llvm-project/clang/test/CodeGenCXX/assign-construct-memcpy.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/assign-construct-memcpy.cpp`
- Purpose: Tests when Clang uses `memcpy` for copy/move construction, assignment, and by-value passing, and how much of the object it copies.
- Key points: `foo` has tail padding; under `POD`, assignment/copy/move can copy all 24 bytes, while non-POD assignment uses only 17 bytes even though construction/byval still copy 24. Study note: the distinction is tail-padding legality for different operations, which directly affects emitted copy size.

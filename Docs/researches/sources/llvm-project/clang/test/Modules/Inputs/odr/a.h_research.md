# Research: sources/llvm-project/clang/test/Modules/Inputs/odr/a.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/odr/a.h`
Defines extern struct `Y` instance `y1`, enum `E`, struct `X` instance `x1`, template `F` with friend operator, and `f()`. Role is ODR mismatch fixture versus `b.h`. Risk/study: conflicting layouts/names intentionally provoke ODR hashing.

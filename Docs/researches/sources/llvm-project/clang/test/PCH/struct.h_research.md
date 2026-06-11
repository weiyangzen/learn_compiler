# Research: sources/llvm-project/clang/test/PCH/struct.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/struct.h`
Helper header defining `Point`, `Point2`, `Fun` with a bit-field plus anonymous union, forward-declared global pointers `fun`/`fun2`, and `S` containing nested struct `Nested`. It is a compact record-layout/state testbed. Integration role is to preload struct/union metadata into the PCH.

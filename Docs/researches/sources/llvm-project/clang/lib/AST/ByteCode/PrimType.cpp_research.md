# Research: sources/llvm-project/clang/lib/AST/ByteCode/PrimType.cpp

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/PrimType.cpp`
Implements `primSize(PrimType)` by dispatching through `TYPE_SWITCH` and returning `sizeof(T)` for the concrete runtime wrapper type. This is tiny but foundational.

Integration role: `primSize` feeds stack layout, frame argument sizing, descriptor allocation, and many alignment calculations. Risk/study note: any mismatch between `PrimType`, `PrimConv`, and actual runtime wrappers becomes a storage-layout bug immediately.

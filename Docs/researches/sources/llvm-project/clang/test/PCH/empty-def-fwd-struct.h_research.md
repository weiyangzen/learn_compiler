# Research: sources/llvm-project/clang/test/PCH/empty-def-fwd-struct.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/empty-def-fwd-struct.h`
Purpose: regression for forward declaration immediately followed by definition in a PCH, plus an internal object requiring constructor use. Important symbols are `struct FVector; struct FVector {}; struct FBox { FVector Min; FBox(int); };` and anonymous-namespace `InvalidBoundingBox(0)`. Dependencies/integration: type completion and internal-linkage object emission from imported PCH. Risk/study note: empty class definition after forward decl used to cause issues.

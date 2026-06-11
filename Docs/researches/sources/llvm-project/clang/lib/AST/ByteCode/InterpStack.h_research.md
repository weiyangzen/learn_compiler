# Research: sources/llvm-project/clang/lib/AST/ByteCode/InterpStack.h

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/InterpStack.h`
Defines the typed stack API: `push`, `pop`, `discard`, `peek`, chunk growth, and type tagging via `ItemTypes`. Alignment is normalized to pointer alignment through `aligned_size()` and `align()` from `PrimType.h`.

Important symbols are `grow`, `peekData`, `shrink`, `StackChunk`, `ChunkSize`, and `toPrimType<T>()`. Dependencies include `FixedPoint`, `IntegralAP`, `MemberPointer`, `PrimType`, and the primitive wrapper classes used in the type mapping.

Integration role: this is the VM’s operand-stack ABI and cleanup mechanism. Risks/study notes: `toPrimType<IntegralAP<true>>()` visibly returns `PT_IntAP` rather than `PT_IntAPS`, which is suspicious because later `TYPE_SWITCH` dispatch uses those tags to pick concrete C++ types for destruction/debugging.

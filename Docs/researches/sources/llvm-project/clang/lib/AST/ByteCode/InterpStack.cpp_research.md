# Research: sources/llvm-project/clang/lib/AST/ByteCode/InterpStack.cpp

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/InterpStack.cpp`
Implements the interpreter operand/temp stack on top of linked 1MB chunks. `clear`, `clearTo`, `peekData`, `shrink`, and `dump` all rely on the parallel `ItemTypes` vector to know what destructors and debug formatting to apply.

Dependencies are `PrimType` switching plus concrete primitive wrappers like `Boolean`, `Floating`, `FixedPoint`, `MemberPointer`, and `Pointer`. Integration role: this is the backing store for VM operands and call arguments.

Risks/study notes: storage management is manual `malloc`/`free` with placement semantics; stack inspection is type-tag-driven rather than introspective. `shrink` only subtracts `StackSize` once after chunk-hopping, so large cross-chunk shrinks are worth auditing carefully, and any bug there would corrupt the interpreter’s global size accounting.

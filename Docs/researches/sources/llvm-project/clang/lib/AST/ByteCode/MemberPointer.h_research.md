# Research: sources/llvm-project/clang/lib/AST/ByteCode/MemberPointer.h

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/MemberPointer.h`
Defines `MemberPointer`: a value carrying an optional base `Pointer`, a `ValueDecl`, a base/derived cast path, and an integer offset. It models both field and method member pointers, plus unresolved “null member pointer” state.

Important symbols are `DeclAndIsDerivedMember`, `Path`/`PathLength`, `PtrOffset`, `toPointer`, `toAPValue`, `compare`, `atInstanceBase`, `takeInstance`, and `withPath`. Dependencies are `Pointer`, `Descriptor`, AST declaration classes, and `PointerIntPair`.

Integration role: this is the VM representation behind `PT_MemberPtr`. Risks/study notes: `getIntegerRepresentation()` is intentionally unreachable, so generic code must not treat member pointers like normal integers/pointers; path memory is externally allocated by `InterpState` or `Program`, so ownership is distributed.

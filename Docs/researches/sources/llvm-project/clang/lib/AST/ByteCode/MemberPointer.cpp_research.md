# Research: sources/llvm-project/clang/lib/AST/ByteCode/MemberPointer.cpp

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/MemberPointer.cpp`
Implements member-pointer runtime behavior that cannot be modeled as a plain raw pointer. `toPointer` resolves field/indirect-field member pointers against an instance base, using interpreter record metadata plus AST base offsets, while method-member pointers stay as member-pointer values.

Important symbols are `toPointer`, `toAPValue`, and `compare`. Dependencies are `Context`, `Program`, `Record`, `Pointer`, AST declaration classes, and `APValue`.

Integration role: this is the bridge between the interpreter’s abstract member-pointer representation and concrete lvalue pointers when an instance is available. Risks/study notes: the code mixes internal offsets, block metadata size, and AST record-layout offsets, so cross-cast correctness is subtle; failures return `nullopt` instead of diagnosing here.

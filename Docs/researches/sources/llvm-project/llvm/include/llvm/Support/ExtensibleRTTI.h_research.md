# Research: sources/llvm-project/llvm/include/llvm/Support/ExtensibleRTTI.h

Source group: `group-006233-90609669b769`
Grouped report: `Docs/researches/groups/group-006233-90609669b769_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ExtensibleRTTI.h`
- Purpose: open-world RTTI system compatible with LLVM casting patterns, for hierarchies extended outside the defining library.
- Important symbols: `RTTIRoot` with `classID()`/`dynamicClassID()`/`isA()`, and CRTP helper `RTTIExtends<ThisT, ParentT, ParentTs...>` adding `classof`.
- Dependencies/integration: depends only on `Compiler.h`; this is a parallel RTTI mechanism to LLVM’s closed-hierarchy `classof` style, not a replacement.
- Risks/study notes: each participating class must define a static `char ID`; multiple inheritance is supported but only public, non-virtual inheritance, and only constructors from the first parent are inherited.

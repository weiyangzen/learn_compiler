# Research: sources/llvm-project/clang/lib/AST/ByteCode/InterpState.cpp

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/InterpState.cpp`
Implements the concrete interpreter runtime state layered on top of the generic `State`. It wires together `Program`, `InterpStack`, `Context`, the bottom/current frame chain, step budgeting, dead-block tracking, and dynamic allocation diagnostics.

Important symbols are both constructors, `~InterpState`, `cleanup`, `deallocate`, `maybeDiagnoseDanglingAllocations`, `getStdAllocatorCaller`, and `noteStep`. Dependencies include `InterpFrame`, `Program`, `DynamicAllocator`, AST declaration/template APIs, and the generic diagnostic machinery in `State`.

Integration role: this is the owning runtime object passed through bytecode execution. Risks/study notes: the second constructor takes `const Function *Func` but does not use it in the visible code; deallocation is split between immediate block destruction, dead-block preservation, and later cleanup, so pointer-lifetime reasoning spans multiple mechanisms.

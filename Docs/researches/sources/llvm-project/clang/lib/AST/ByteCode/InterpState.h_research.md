# Research: sources/llvm-project/clang/lib/AST/ByteCode/InterpState.h

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/InterpState.h`
Declares the full interpreter state object and its allocation helpers. It owns `Program`, `InterpStack`, `Context`, current/bottom frames, step counters, speculative-diagnostic state, dead blocks, temporary allocators, and evaluation metadata such as `EvalLocation` and `EvaluatingDecl`.

Important symbols are `deallocate`, `getAllocator`, `maybeDiagnoseDanglingAllocations`, `allocAP`, `allocFloat`, `allocMemberPointerPath`, `noteStep`, and the RAII helper `InterpStateCCOverride`. It depends on `Context`, `DynamicAllocator`, `Floating`, `Function`, `InterpFrame`, `InterpStack`, and `State`.

Integration role: this header is the main runtime contract consumed by the interpreter and helper routines. Risks/study notes: many fields are public and mutation-heavy, so invariants are social rather than encapsulated; allocator ownership is mixed between `DynamicAllocator` and a bump allocator for transient runtime objects.

# Research: sources/llvm-project/llvm/include/llvm/Analysis/ObjCARCInstKind.h

Source group: `group-006160-c356e51f86f6`
Grouped report: `Docs/researches/groups/group-006160-c356e51f86f6_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/ObjCARCInstKind.h`
- Purpose: defines the ARC instruction-kind taxonomy and core classification predicates.
- Important symbols: `ARCInstKind` enum, `IsUser`, `IsRetain`, `IsAutorelease`, `IsForwarding`, `IsNoopOnNull`, `IsAlwaysTail`, `IsNoThrow`, `CanInterruptRV`, `GetFunctionClass`, `GetBasicARCInstKind`, `GetARCInstKind`, `CanDecrementRefCount`.
- Dependencies: depends only on IR instruction/function types.
- Integration role: foundational classifier used by ARC analyses/optimizations to reason about equivalence classes of runtime and user operations rather than raw IR instructions.
- Risks/study notes: `GetBasicARCInstKind` is intentionally fast and conservative, only inspecting direct called functions on `CallInst`; callers needing full classification should use `GetARCInstKind`.

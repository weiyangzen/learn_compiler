# Research: sources/llvm-project/llvm/lib/Analysis/ObjCARCInstKind.cpp

Source group: `group-006259-c119277c971c`
Grouped report: `Docs/researches/groups/group-006259-c119277c971c_research.md`

## `sources/llvm-project/llvm/lib/Analysis/ObjCARCInstKind.cpp`
- Purpose: classifies IR values/calls into ARC-specific instruction categories and exposes property predicates over those categories.
- Important symbols/config: `operator<<` for `ARCInstKind`; `GetFunctionClass`, `GetARCInstKind`; property queries including `IsUser`, `IsRetain`, `IsAutorelease`, `IsForwarding`, `IsNoopOnNull`, `IsNoopOnGlobal`, `IsAlwaysTail`, `IsNeverTail`, `IsNoThrow`, `CanInterruptRV`, `CanDecrementRefCount`.
- Dependencies: `ObjCARCInstKind.h`, `ObjCARCAnalysisUtils.h`, `IR/Intrinsics.h`; hardwires knowledge of Objective-C intrinsics and delegates unknown calls to `GetCallSiteClass`.
- Integration role: central semantic classifier for ARC opts. It maps LLVM ObjC intrinsics to optimizer meaning, ignores ARC annotation intrinsics, and treats many ordinary IR opcodes as inert/pass-through for ARC.
- Risks/study notes: this file is intentionally semantic and name/intrinsic-sensitive; new intrinsics or changed runtime semantics must be reflected here. The inert/use-only intrinsic whitelists are conservative and incomplete by comment, so behavior may skew toward missed optimization rather than unsoundness.

# Research: sources/llvm-project/llvm/include/llvm/Analysis/ObjCARCAnalysisUtils.h

Source group: `group-006160-c356e51f86f6`
Grouped report: `Docs/researches/groups/group-006160-c356e51f86f6_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/ObjCARCAnalysisUtils.h`
- Purpose: common ARC analysis helpers for classifying values, tracking RC identity, caching metadata-kind IDs, and detecting ARC-relevant modules.
- Important symbols: `EnableARCOpts`, `ModuleHasARC`, `GetUnderlyingObjCPtr`, `GetUnderlyingObjCPtrCached`, `GetRCIdentityRoot`, `GetArgRCIdentityRoot`, `IsPotentialRetainableObjPtr`, `GetCallSiteClass`, `IsObjCIdentifiedObject`, `ARCMDKindCache`.
- Dependencies: uses `ObjCARCInstKind`, `ValueTracking`, IR constants/module/value handles, and optionally `AAResults`.
- Integration role: lightweight shared utility layer for ARC optimizations and analyses to normalize retain/release targets and metadata handling.
- Risks/study notes: many helpers deliberately know about forwarding ARC calls and special global/section names; those are semantic shortcuts, not general pointer rules. Cache invalidation for `GetUnderlyingObjCPtrCached` relies on value handles remaining alive.

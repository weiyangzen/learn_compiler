# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LibcallLoweringInfo.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LibcallLoweringInfo.h`
- Purpose: declares per-subtarget runtime-libcall selection state and corresponding new/legacy pass-manager analysis wrappers.
- Important symbols: `LibcallLoweringInfo` storing `RTLIB::LibcallImpl` choice per `RTLIB::Libcall`, query/set APIs, fallback `getMemcpyImpl`, module-scoped cache `LibcallLoweringModuleAnalysisResult`, new-PM `LibcallLoweringModuleAnalysis`, and legacy `LibcallLoweringInfoWrapper`.
- Dependencies: runtime-libcall metadata (`RuntimeLibcallInfo.h`, `RuntimeLibcalls.h`), `TargetSubtargetInfo`, `TargetMachine`, pass-manager APIs, and legacy `ImmutablePass`.
- Integration role: centralizes which concrete helper routine and calling convention backend lowering should use for each libcall on a given subtarget.
- Risks/invariants: cache key is `TargetSubtargetInfo *`; lifetime and identity must remain stable. Unsupported libcalls are represented explicitly, and `getMemcpyImpl` silently falls back to memmove if memcpy is unavailable.
- Study notes: this header is mostly policy/cache plumbing; the important semantic distinction is between abstract libcall IDs and chosen concrete `LibcallImpl`s.

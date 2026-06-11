# Research: sources/llvm-project/llvm/lib/CodeGen/LibcallLoweringInfo.cpp

Source group: `group-006283-949bdcf704a7`
Grouped report: `Docs/researches/groups/group-006283-949bdcf704a7_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LibcallLoweringInfo.cpp`
- Purpose: initializes and exposes runtime-libcall lowering choices for a target/subtarget, with both new-PM and legacy pass wrappers.
- Important symbols: `LibcallLoweringInfo` constructor scans all `RTLIB::libcall_impls()` and records the first available implementation per abstract `RTLIB::Libcall`, then calls `Subtarget.initLibcallLoweringInfo(*this)` for target customization; `LibcallLoweringModuleAnalysis` and `LibcallLoweringInfoWrapper` provide pass-manager integration.
- Dependencies: relies on `RuntimeLibcallsInfo`, `TargetSubtargetInfo`, `TargetMachine`, and LLVM analysis invalidation/preservation plumbing.
- Integration role: centralizes the mapping from abstract runtime operations to concrete library implementations available for the current module/target, so later lowering code can query a prepared table instead of rediscovering availability.
- Risks: the constructor explicitly uses a “first available wins” policy marked as a FIXME, so ordering of available implementations can matter until generated predicates replace this hack.
- Study notes: most of this file is analysis-wrapper infrastructure. The real semantic choice is the availability scan plus target hook refinement through `initLibcallLoweringInfo()`.

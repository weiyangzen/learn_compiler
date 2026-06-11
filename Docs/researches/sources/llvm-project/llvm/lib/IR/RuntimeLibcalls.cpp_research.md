# Research: sources/llvm-project/llvm/lib/IR/RuntimeLibcalls.cpp

Source group: `group-006352-19aa634f9542`
Grouped report: `Docs/researches/groups/group-006352-19aa634f9542_research.md`

## `sources/llvm-project/llvm/lib/IR/RuntimeLibcalls.cpp`
Purpose: target-sensitive description of runtime libcalls, availability, names, calling conventions, and synthesized LLVM function types/attributes. Important symbols/configuration: `RuntimeLibcallsInfo` constructors, vector-library enablement (`SLEEFGNUABI`, `ArmPL`, `AMDLIBM`), `getFunctionTy`, `hasVectorMaskArgument`, `isAAPCS_ABI`, and `darwinHasExp10`.
Dependencies/integration: generated tables from `RuntimeLibcalls.inc`, `Triple`, `DataLayout`, `ARMTargetParser`, module target triple, and attribute construction APIs. Risks/study notes: this is ABI-critical code; function signatures/attrs vary by target and libcall implementation, and unsupported combinations return empty `{}` rather than asserting.

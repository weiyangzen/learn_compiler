# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenAMDGPU.cpp

Source group: `group-004855-ade32cdd4105`
Grouped report: `Docs/researches/groups/group-004855-ade32cdd4105_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenAMDGPU.cpp`
- Purpose: Emits AMDGPU/HIP-specific CIR module metadata.
- Important symbols/configuration: `emitAMDGPUMetadata()` sets module attrs for code object version and HIP printf kind; printf kind is `"hostcall"` vs `"buffered"` based on `TargetOptions::AMDGPUPrintfKindVal`.
- Dependencies/integration: Uses `CIRGenModule`, target options, CIR dialect attribute names, and module attribute setting.
- Risks/study notes: Metadata emission is conditional and silent when options are unset; visible scope is module attributes only, not instruction-level lowering.

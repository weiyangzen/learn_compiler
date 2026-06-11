# Research: sources/llvm-project/clang/lib/CIR/CodeGen/Targets/AMDGPU.cpp

Source group: `group-004866-bed6240ffaef`
Grouped report: `Docs/researches/groups/group-004866-bed6240ffaef_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/Targets/AMDGPU.cpp`
- Purpose: AMDGPU-specific function/global attribute emission for CIR.
- Important symbols: `requiresAMDGPUProtectedVisibility`, `setAMDGPUTargetFunctionAttributes`, and helpers for flat work-group size, waves-per-EU, SGPR/VGPR counts, max workgroups, cluster dims, IEEE mode, and waitcnt profiling.
- Core behavior: maps Clang/HIP/OpenCL/CUDA attributes and codegen options into string-valued CIR function attrs such as `cir.amdgpu-flat-work-group-size`, `cir.amdgpu-waves-per-eu`, `cir.amdgpu-num-sgpr`, and sets calling convention `AMDGPUKernel` for HIP kernels.
- Dependencies: `CIRGenModule`, `TargetInfo.h`, Clang attribute/decl/target APIs, CIR dialect, LLVM string/raw_ostream utilities.
- Integration role: invoked from AMDGPU target info hooks to attach backend-relevant metadata to CIR functions/globals before lowering.
- Risks: attributes are encoded as ad hoc string attrs, so consumers must agree exactly on spelling/format. This file assumes prior semantic validation of attribute expressions and uses `EvaluateKnownConstInt` directly.
- Study notes: useful when tracing how user-facing kernel attributes become CIR-level metadata. `requiresAMDGPUProtectedVisibility` also affects symbol visibility policy for GPU entities.

# Research: sources/llvm-project/clang/lib/CIR/CodeGen/TargetInfo.cpp

Source group: `group-004866-bed6240ffaef`
Grouped report: `Docs/researches/groups/group-004866-bed6240ffaef_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/TargetInfo.cpp`
- Purpose: implements target-specific CIR codegen helpers and factory functions for ABI/target behavior.
- Important symbols: `isEmptyRecordForLayout`, `isEmptyFieldForLayout`, target classes `AMDGPUTargetCIRGenInfo`, `X8664TargetCIRGenInfo`, `NVPTXTargetCIRGenInfo`, and factories `createAMDGPUTargetCIRGenInfo`, `createNVPTXTargetCIRGenInfo`, `createX8664TargetCIRGenInfo`.
- Core behavior: provides record-emptiness checks for layout decisions; AMDGPU overrides global address space choice, alloca address space, and protected visibility handling; NVPTX sets kernel-related attributes/calling conventions for CUDA/OpenCL device functions; x86_64 currently inherits defaults.
- Dependencies: `ABIInfo`, `CIRGenFunction`, `CIRGenModule`, MLIR ptr memory-space interface, Clang address-space and attribute machinery, CIR attrs/dialect.
- Integration role: target customization layer used by the generic codegen pipeline to apply ABI and backend-specific conventions without scattering target conditionals everywhere.
- Risks: several device-specific metadata/parameter-attribute branches are NYI. Address-space logic is intentionally restricted to “address space agnostic languages only” in some paths, so misuse outside those assumptions would be incorrect.
- Study notes: compare this with `TargetInfo.h` first, then inspect AMDGPU/NVPTX overrides to see what the generic layer expects targets to customize.

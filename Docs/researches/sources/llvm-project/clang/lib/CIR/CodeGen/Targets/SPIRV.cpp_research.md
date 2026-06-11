# Research: sources/llvm-project/clang/lib/CIR/CodeGen/Targets/SPIRV.cpp

Source group: `group-004866-bed6240ffaef`
Grouped report: `Docs/researches/groups/group-004866-bed6240ffaef_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/Targets/SPIRV.cpp`
- Purpose: minimal SPIR-V target specialization for CIR.
- Important symbols: `SPIRVABIInfo`, `SPIRVTargetCIRGenInfo`, `createSPIRVTargetCIRGenInfo`.
- Core behavior: if emitting OpenCL and the function’s `DeviceKernelAttr` uses OpenCL spelling, sets the CIR calling convention to `SpirKernel`; skips declarations.
- Dependencies: `CIRGenModule`, `TargetInfo.h`, Clang attributes/decls, CIR dialect.
- Integration role: per-target hook used to mark SPIR-V/OpenCL kernels correctly for later lowering.
- Risks: implementation is intentionally narrow; only kernel calling-convention tagging is visible here. Any additional SPIR-V ABI requirements must live elsewhere or are not yet implemented.
- Study notes: contrast with AMDGPU/NVPTX support to gauge current SPIR-V maturity in CIR codegen.

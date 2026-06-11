# Research: sources/llvm-project/clang/lib/CodeGen/Targets/SPIR.cpp

Source group: `group-004896-9646807e7226`
Grouped report: `Docs/researches/groups/group-004896-9646807e7226_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/SPIR.cpp`
- Purpose: shared SPIR/SPIR-V codegen support covering calling conventions, SPIR-V kernel argument ABI, AMDGCN-specific SPIR-V ABI, OpenCL/HLSL/SPIR-V target extension types, null-pointer materialization, and some AMD atomic/kernel metadata.
- Important symbols: `CommonSPIRABIInfo::setCCs`, `SPIRVABIInfo::classifyKernelArgumentType/computeInfo`, `AMDGCNSPIRVABIInfo::{numRegsForType,classifyReturnType,classifyKernelArgumentType,classifyArgumentType}`, `computeSPIRKernelABIInfo`, `CommonSPIRTargetCodeGenInfo::{getOpenCLType,getHLSLType,getNullPointer}`, `SPIRVTargetCodeGenInfo::{setCUDAKernelCallingConvention,setTargetAttributes,setTargetAtomicMetadata}`.
- Dependencies/integration: depends on SPIR/SPIR-V calling conventions, OpenCL builtin/image types, HLSL resource attrs and inline SPIR-V types, `HLSLBufferLayoutBuilder`, AMD HIP kernel metadata, address-space remapping for kernel pointers, and AMD atomic option metadata.
- Risks/study notes: this file mixes ABI lowering with type-system lowering. Kernel args are special-cased heavily, especially for SPIR-V and AMD vendor mode. Null pointers in non-generic AS are intentionally emitted as addrspacecasts from generic null, except for some function-pointer/constant cases; that is a key portability detail.

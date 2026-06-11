# Research: sources/llvm-project/clang/lib/CodeGen/Targets/AMDGPU.cpp

Source group: `group-004895-086a0e8b443e`
Grouped report: `Docs/researches/groups/group-004895-086a0e8b443e_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/AMDGPU.cpp`
Purpose: implements AMDGPU ABI lowering for normal functions and kernels, AMDGPU-specific function/global attributes, address-space semantics, sync scopes, atomic metadata, and OpenCL device-enqueue kernel wrapping.

Important symbols/configuration:
- `AMDGPUABIInfo : DefaultABIInfo`:
  - `MaxNumRegsForArgsRet = 16`.
  - `numRegsForType`: estimates VGPR/register pressure for scalars, vectors, records.
  - HFA-like policy is permissive: `isHomogeneousAggregateBaseType` returns true; size constraint enforced by register count.
  - `classifyReturnType`, `classifyKernelArgumentType`, `classifyArgumentType`, `computeInfo`, `EmitVAArg`.
  - Kernel args are always direct from a special buffer; aggregates often become `IndirectAliased` in constant AS.
  - HIP kernel pointer coercion: `coerceKernelArgumentType` converts generic pointers to device/global AS.
- `containsOnlyPackableIntegerTypes`: helper deciding whether small aggregates should be packed into integer registers rather than preserved structurally.
- `AMDGPUTargetCodeGenInfo`:
  - disables libcalls with `supportsLibCall() = false`.
  - `setFunctionDeclAttributes` handles `ReqdWorkGroupSize`, flat workgroup size, waves/EU, SGPR/VGPR counts, max workgroups, cluster dims.
  - `setTargetAttributes` handles protected visibility promotion and AMDGPU codegen attrs (`amdgpu-ieee`, waitcnt profiling).
  - overrides kernel CC, null pointers, sret AS, global var AS, sync scope strings, atomic metadata, enqueued-block kernel creation, static extern C alias policy, DWARF bitfield separators, CUDA kernel CC.
- Helper functions on `CodeGenModule`: `handleAMDGPUFlatWorkGroupSizeAttr`, `handleAMDGPUWavesPerEUAttr`.

Dependencies:
- `ABIInfoImpl.h`, `TargetInfo.h`, C++ AST decls, LLVM string helpers, `llvm/Support/AMDGPUAddrSpace.h`.
- Uses Clang language modes for OpenCL/HIP/CUDA and target AS mappings.

Integration role:
- Defines how AMDGPU device code crosses the ABI boundary: register budgeting, packing, byref/byval decisions, kernel parameter address spaces, metadata, and runtime handle generation.
- Bridges frontend attributes into LLVM AMDGPU function attributes and metadata expected by the backend/runtime.

Risks:
- Register estimation is approximate and policy-driven; wrong `numRegsForType` behavior changes by-value vs by-reference ABI choices.
- Address-space correctness is central: null pointer emission, kernel pointer coercion, sret AS, and global AS selection all affect backend legality.
- `containsOnlyPackableIntegerTypes` recursively changes ABI shape for small structs; subtle field-type changes can change calling convention.
- `createEnqueuedBlockKernel` emits runtime-handle metadata/sections and OpenCL arg metadata; runtime/backend coupling is tight.

Study notes:
- Separate “normal function ABI” from “kernel ABI”; they follow different rules.
- The most important target hooks here are address-space related, not just arg classification.
- For atomics, note the metadata-based communication to later AMDGPU optimization/lowering passes.

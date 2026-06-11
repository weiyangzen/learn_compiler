# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsAMDGPU.td

Source group: `group-006207-7e2fee356af9`
Grouped report: `Docs/researches/groups/group-006207-7e2fee356af9_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsAMDGPU.td`
Defines the AMDGPU/R600 LLVM intrinsic surface in TableGen. This is not lowering logic itself; it is the schema that gives each intrinsic its LLVM name, overload shape, argument/return types, memory/convergence attributes, Clang builtin mapping, and extra backend metadata such as resource-argument position.

Purpose and structure:
- Starts with reusable address-space pointer types (`flat_ptr_ty`, `global_ptr_ty`, `local_ptr_ty`) and helper classes for common preload-register intrinsics. The opening comments explicitly document UB around missing preloaded registers and why many return values are `noundef`.
- Splits target namespaces with `let TargetPrefix = "r600"` and later `"amdgcn"`. R600 covers older texture/math/barrier intrinsics; `amdgcn` is the large modern ABI/instruction surface.
- Major AMDGCN groups are easy to read by section comments: ABI special intrinsics, instruction intrinsics, image intrinsics, atomic/image atomic, buffer/tbuffer, interpolation/LDS, wave control/shuffle/reduce, cache/prefetch/wait/barrier, matrix/deep-learning ops, and backend-internal control-flow helpers.

Important symbols/configuration:
- Core base classes: `Intrinsic`, `DefaultAttrsIntrinsic`, `PureIntrinsic`, `ClangBuiltin`, `AMDGPURsrcIntrinsic`.
- `AMDGPURsrcIntrinsic` tags resource/image intrinsics with `RsrcArg` and `IsImage`; this is backend-facing metadata for memory operands.
- The dimension-aware image framework is the main abstraction layer:
  `AMDGPUArg`, `AMDGPUDimProps`, `AMDGPUSampleVariant`, `AMDGPUDimProfile`, `AMDGPUImageDimIntrinsicEval`, `AMDGPUImageDimIntrinsic`.
  These generate full intrinsic families across dimension, sample mode, gradients, mip/lod/clamp, atomics, and MSAA.
- Buffer resource types are explicit pseudo-pointer address spaces:
  `AMDGPUBufferRsrcTy` (addrspace 8) and `AMDGPUBufferFatPointerTy` (addrspace 7). Many newer intrinsics prefer these over raw `<4 x i32>` descriptors.
- GFX-generation defsets (`AMDGPUWMMAIntrinsicsGFX11`, `...GFX12`, `AMDGPUMFMAIntrinsics908/90A/940/950`, etc.) group ISA-specific matrix and tensor families.

Dependencies and integration role:
- Depends on LLVM TableGen intrinsic infrastructure and shared type/property vocabulary (`LLVMMatchType`, `ImmArg`, `Range`, `Align`, `NoCapture`, `SDNPMemOperand`, `SDNPMayLoad/Store`, etc.).
- Integrates Clang frontend builtins to LLVM IR via `ClangBuiltin<"...">` on many definitions.
- Feeds backend selection/lowering with precise memory, convergence, volatility/cachepolicy, and operand-index information. Comments often describe immediate bit encodings that later passes/selectors must honor.

Risks and sharp edges visible here:
- Attribute correctness is critical: many intrinsics encode UB constraints in comments only (uniform arguments, valid calling convention, whole-wave/WQM assumptions, volatile encoded in cachepolicy bit 31, target-specific cachepolicy layouts).
- The image/buffer generators are heavily index-driven; changing argument order can silently break `ImmArg` indices, `RsrcArg`, or mem-operand generation.
- There is substantial gfx-version drift: many comments describe different meanings for the same immediate bits across gfx9/gfx10/gfx11/gfx12/gfx1250.
- Several intrinsics are marked deprecated or “backend internal only”; callers must not treat the file as a uniformly stable frontend API.

Study notes:
- For image intrinsics, trace `AMDGPUDimProps` -> `AMDGPUSampleVariants` -> `AMDGPUDimProfile` -> `AMDGPUImageDimIntrinsic`.
- For buffer intrinsics, compare the raw/struct/ptr variants; the repeated pattern is resource, indexing mode, cachepolicy immediate, then memory effect.
- For modern accelerator support, the most important late sections are WMMA/SWMMAC/MFMA/tensor/async-cluster intrinsics, which encode the rapidly expanding gfx11+ / gfx12+ matrix ISA surface.

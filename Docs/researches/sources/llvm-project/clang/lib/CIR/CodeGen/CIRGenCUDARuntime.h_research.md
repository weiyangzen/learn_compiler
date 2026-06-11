# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCUDARuntime.h

Source group: `group-004858-613fb4d125b0`
Grouped report: `Docs/researches/groups/group-004858-613fb4d125b0_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCUDARuntime.h`
Purpose: abstract interface for CUDA runtime-specific code generation in CIR.

Important symbols/configuration:
- `CIRGenCUDARuntime` stores `CIRGenModule &cgm`.
- Pure virtual interface:
  - `emitDeviceStub`
  - `getKernelHandle`
  - `getKernelStub`
- Shared virtual behavior:
  - `emitCUDAKernelCallExpr`
- Factory:
  - `createNVCUDARuntime(CIRGenModule &cgm)`

Dependencies:
- CIR dialect header for `cir::FuncOp`
- Forward declarations for kernel call AST and CIRGen types

Integration role:
- Defines the boundary between generic CIR codegen and vendor/runtime-specific CUDA launch handling.
- Keeps kernel-handle management abstract, which matches the CUDA vs HIP differences visible in the NV implementation.

Risks:
- Interface is intentionally narrow; any runtime feature outside stubs/handles/call-expr lowering will require widening it.
- Uses raw `mlir::Operation *` for handles/stubs, which is flexible but weakly typed.

Study notes:
- Read this before `CIRGenCUDANV.cpp`; it explains which responsibilities are runtime-polymorphic.
- The handle/stub split is important because the concrete implementation uses different symbol identities for CUDA and HIP.

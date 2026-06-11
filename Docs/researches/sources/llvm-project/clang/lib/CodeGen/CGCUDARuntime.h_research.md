# Research: sources/llvm-project/clang/lib/CodeGen/CGCUDARuntime.h

Source group: `group-004873-7a038261d121`
Grouped report: `Docs/researches/groups/group-004873-7a038261d121_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGCUDARuntime.h`
Purpose: abstract interface for CUDA runtime code generation, with a small shared data model for device-variable registration.

Important symbols/configuration:
- `CGCUDARuntime`: base class holding `CodeGenModule &CGM`.
- `DeviceVarFlags`: compact description of device globals passed to the runtime:
  - `DeviceVarKind { Variable, Surface, Texture }`
  - bits for `Extern`, `Constant`, `Managed`, `Normalized`
  - `SurfTexType` payload for surface/texture kind encoding
- Virtual API:
  - kernel call lowering: `EmitCUDAKernelCallExpr`, `EmitCUDADeviceKernelCallExpr`
  - stub emission: `emitDeviceStub`
  - registration/finalization: `handleVarRegistration`, `finalizeModule`
  - naming/identity: `getDeviceSideName`, `getKernelHandle`, `getKernelStub`
  - host shadow linkage adjustment: `internalizeDeviceSideVar`
- Factory: `CreateNVCUDARuntime`.

Dependencies:
- Depends on AST decl/expression types, LLVM globals/calls, and offloading utility declarations.
- Designed to be consumed by `CodeGenModule`/`CodeGenFunction`.

Integration role:
- Stable interface between generic CodeGen and a concrete CUDA/HIP runtime backend.
- `DeviceVarFlags` is the schema carried from AST classification into runtime registration/offloading metadata emission.

Risks:
- Bitfield packing in `DeviceVarFlags` is efficient but easy to misuse if more state is added.
- The interface mixes host compilation concerns, device compilation concerns, and offloading metadata responsibilities.

Study notes:
- Read together with `CGCUDANV.cpp`; nearly every virtual here is implemented there.
- `internalizeDeviceSideVar` is easy to overlook but important for host-shadow symbol correctness.

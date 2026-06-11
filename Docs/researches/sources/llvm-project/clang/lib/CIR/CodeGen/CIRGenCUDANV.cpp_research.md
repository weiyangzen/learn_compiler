# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCUDANV.cpp

Source group: `group-004858-613fb4d125b0`
Grouped report: `Docs/researches/groups/group-004858-613fb4d125b0_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCUDANV.cpp`
Purpose: NVIDIA CUDA/HIP-specific `CIRGenCUDARuntime` implementation for emitting kernel stubs and host-side kernel launch glue.

Important symbols/configuration:
- `CIRGenNVCUDARuntime` derives from `CIRGenCUDARuntime`.
- State:
  - `prefix` selects `"cuda"` vs `"hip"`
  - `kernelHandles` maps a device stub name to the symbol used as the host-visible kernel handle
  - `kernelStubs` maps that handle back to the stub op
  - `deviceMC` stores a CUDA device-side `MangleContext`
- Key methods:
  - `prepareKernelArgs` builds `void *args[]` by allocating an array and storing addresses of local kernel parameters
  - `emitDeviceStubBodyNew` emits the CUDA 9+/HIP “new launch API” path using `[cuda|hip]LaunchKernel` plus `__cudaPopCallConfiguration`/`__hipPopCallConfiguration`
  - `emitDeviceStub` patches HIP globals, then selects new-launch vs legacy path
  - `getKernelHandle` chooses function handle reuse for CUDA or creates/stabilizes a global handle for HIP

Dependencies:
- `CIRGenCUDARuntime`, `CIRGenFunction`, `CIRGenModule`
- AST runtime lookups through `TranslationUnitDecl`, `DeclContext::lookup`, `FunctionDecl`
- CUDA/HIP language options: `OffloadViaLLVM`, `HIP`, `GPUDefaultStream`, `HIPUseNewLaunchAPI`
- CIR ops for allocas, ptr stride, casts, global references, runtime calls

Integration role:
- Bridges host-generated CIR and CUDA/HIP runtime entrypoints.
- Materializes launch configuration state from runtime helpers, packages kernel arguments, resolves the kernel symbol/handle, and emits the actual runtime call.
- Supports the divergence between CUDA and HIP symbol models: CUDA can use the stub/function directly, HIP may require a dedicated global handle.

Risks:
- Legacy launch path is entirely NYI.
- `OffloadViaLLVM` is explicitly rejected in constructor and again in stub emission.
- Runtime function discovery depends on AST declarations already being present in the TU; missing `cudaLaunchKernel`/`hipLaunchKernel` declarations are a hard error.
- MSVC CUDA stub handling is NYI.
- Handle bookkeeping is subtle: reused names with changed functions trigger different update behavior for HIP vs non-HIP.

Study notes:
- The most important control point is `emitDeviceStubBodyNew`; it shows the whole launch protocol.
- Trace `kernelHandles`/`kernelStubs` together to understand host/device symbol identity rules.
- The `GPUDefaultStream` suffix logic (`_spt`, `_ptsz`) is one of the few visible runtime-configuration decisions in this subset.

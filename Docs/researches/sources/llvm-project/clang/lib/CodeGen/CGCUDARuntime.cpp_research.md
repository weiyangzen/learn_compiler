# Research: sources/llvm-project/clang/lib/CodeGen/CGCUDARuntime.cpp

Source group: `group-004873-7a038261d121`
Grouped report: `Docs/researches/groups/group-004873-7a038261d121_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGCUDARuntime.cpp`
Purpose: shared CUDA runtime logic that is runtime-agnostic, mainly for emitting kernel-call expressions on device and host sides.

Important symbols/configuration:
- `emitGetParamBuf`: synthesizes a call to `cudaGetParameterBuffer`, computing packed parameter size/alignment from the kernel prototype.
- `CGCUDARuntime::EmitCUDADeviceKernelCallExpr`:
  - Checks that the config call is `cudaLaunchDevice`.
  - Allocates/fills a parameter buffer with packed kernel arguments.
  - Rewrites launch-call args 0 and 1 to the kernel function pointer and param buffer.
- `CGCUDARuntime::EmitCUDAKernelCallExpr`:
  - Host-side control flow wrapper that evaluates launch config and only emits the stub call if config succeeds.

Dependencies:
- Uses `CGCall`, `CodeGenFunction`, AST CUDA call nodes, `FunctionProtoType`, and Clang call-argument lowering.
- Depends on builtin declarations exposed by the AST context (`getcudaGetParameterBufferDecl`, `getcudaLaunchDeviceDecl`).

Integration role:
- Sits above concrete runtime subclasses: generic kernel-call AST lowering feeds into runtime-specific stub generation in `CGCUDANV.cpp`.
- Encodes the parameter-buffer ABI for device-side launches.

Risks:
- Parameter layout is manually recomputed from `TypeInfoInChars`; ABI drift here would break device launches.
- `EmitCUDADeviceKernelCallExpr` relies on exact argument slot replacements for the launch config call.
- Control flow uses conditional evaluation blocks; exception or cleanup interactions matter.

Study notes:
- Compare device-side packed-buffer logic here with host-side launch stub packing in `CGCUDANV.cpp`.
- The key distinction is AST lowering of `<<<>>>` syntax versus runtime registration/emission.

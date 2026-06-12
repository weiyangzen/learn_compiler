# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/CUDA/CUFDeviceFuncTransform.cpp

## Purpose
`CUFDeviceFuncTransform.cpp` moves CUDA Fortran device/global/host-device functions into the GPU module, converts definitions to `gpu.func`, preserves required host stubs, and clones device-reachable callees.

## Important APIs/Data Structures
The pass is `CUFDeviceFuncTransform`. Main helpers are `createGPUFuncOp`, `createHostStub`, and `isDeviceFunc`. It uses `cuf::ProcAttributeAttr`, `cuf::LaunchBoundsAttr`, `cuf::ClusterDimsAttr` indirectly through launch lowering, `gpu::GPUModuleOp`, `gpu::GPUFuncOp`, `IRMapping`, `SetVector`, and `StringSet`.

## Control Flow
`runOnOperation` creates or gets the GPU module, discovers functions with CUDA procedure attributes, gathers ordinary functions called from device functions and CUF kernels, rejects dynamic dispatch with TODOs, and detects device functions referenced by derived-type binding tables that must remain in the host module. It clones non-device callees into the GPU module. For each device function, declarations are cloned and global declarations are marked as kernels when needed; definitions are converted to `gpu.func`, `func.return` is replaced with `gpu.return`, launch-bound NVVM attributes are set, and non-host-device originals are erased or replaced by empty host stubs as required.

## Dependencies
The file depends on CUF common helpers, FIR/CUF/FIRAttr dialect support, internal name utilities, MLIR GPU, NVVM, LLVM, SCF, CF, index dialects, region utilities, and pass infrastructure.

## Integration Points
This pass prepares the GPU module consumed by CUF op conversion, GPU-to-NVVM/LLVM lowering, registration in `CUFAddConstructor`, and kernel launch lowering. Host stubs keep symbols available for kernel registration and binding-table references.

## Risks
Dynamic dispatch in device code and CUF kernels is a TODO. Cloning called functions can miss indirect symbol uses outside `fir.call`. `createHostStub` creates a return with no operands, so it is only safe for CUDA globals or kept symbols where the host body should not actually be executed with results. Correct launch-bound and cluster attributes depend on compute capability and attribute presence.

## Test/Build Signals
Tests should cover device, global, grid-global, and host-device procedures; declarations versus definitions; called helper cloning; derived-type binding tables; launch bounds and cluster attributes; host stub retention; return conversion; and TODO diagnostics for dispatch. Build signals include GPU/NVVM dialect linkage and CUF pass generation.

# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/CUDAIntrinsicCall.h

## Purpose
`CUDAIntrinsicCall.h` declares CUDA Fortran intrinsic lowering support by extending the generic FIR intrinsic library with NVVM/CUDA-specific handlers.

## Important APIs/Data Structures
- `CUDAIntrinsicLibrary` derives from `IntrinsicLibrary`.
- Handler methods cover atomics, barriers, cluster/grid/block/warp queries, CUDA stream default/synchronize/destroy helpers, fences, sync/vote/match intrinsics, NVVM time, LDXX helpers, and TMA bulk operations.
- `findCUDAIntrinsicHandler` resolves a CUDA intrinsic name to an intrinsic handler.

## Control Flow
The header only declares handlers. Implementations are expected to match intrinsic names, lower argument lists as `mlir::Value` or `ExtendedValue` arrays, and emit NVVM/LLVM/FIR operations or runtime calls.

## Dependencies
It depends on the generic intrinsic call builder and MLIR NVVM dialect.

## Integration Points
CUDA Fortran intrinsic lowering uses this specialized library when resolving intrinsic names in device-related contexts. CUF/common utilities and NVVM dialect operations provide surrounding GPU lowering support.

## Risks
Handlers vary in return convention: some return `mlir::Value`, some `ExtendedValue`, and some `void`. Atomic and vector forms require exact type and extent handling. NVVM intrinsic availability and signatures can change.

## Test/Build Signals
Tests should cover atomic operations, sync/thread/warp/grid queries, CUDA stream helpers, memory fences, vote/match intrinsics, TMA bulk operations, and handler lookup by name. Build coverage catches NVVM dialect API changes.

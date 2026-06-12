# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/CUDA/CUFOpConversion.cpp

## Purpose
`CUFOpConversion.cpp` lowers CUDA Fortran dialect operations to FIR, GPU dialect operations, runtime calls, and device-address substitutions. It handles data transfers, kernel launches, descriptor synchronization, and host-side declarations of registered device globals.

## Important APIs/Data Structures
The pass is `CUFOpConversion`. Reusable pattern APIs are `cuf::populateCUFToFIRConversionPatterns` and `cuf::populateFIRCUFConversionPatterns`. Patterns include `CUFDataTransferOpConversion`, `CUFLaunchOpConversion`, `CUFSyncDescriptorOpConversion`, and `DeclareOpConversion`. Helpers include `inDeviceContext`, `createConvertOp`, `isDstGlobal`, `getShapeFromDecl`, `emboxSrc`, and `emboxDst`.

## Control Flow
`runOnOperation` first converts CUF operations using FIR/CUDA runtime/GPU patterns under a partial conversion. Data transfer conversion chooses host-to-device, device-to-host, or device-to-device modes; emits pointer-to-pointer runtime calls for raw transfers; boxes scalar constants or descriptors when needed; and selects descriptor runtime calls for descriptor transfers and global descriptors. Kernel launch conversion maps `cuf.kernel_launch` to `gpu.launch_func`, builds grid/block/cluster sizes, handles streams through `cuf.stream_cast`, substitutes registered global descriptors with `cuf.device_address`, and propagates CUDA procedure attributes. Descriptor sync emits a runtime synchronization call. A second conversion pass rewrites eligible `fir.declare` operations to use `cuf.device_address` for registered device globals.

## Dependencies
The file depends on CUF ops, CUF common builders, CUDA descriptor runtime builders, FIR LLVM type conversion, FIR and HLFIR dialects, data layout, CUDA memory/descriptor/runtime headers, OpenACC dialect for device-context detection, MLIR LLVM conversion pattern support, GPU dialect, and dialect conversion.

## Integration Points
This is a central CUF lowering pass. It produces `gpu.launch_func` consumed by `CUFGPUToLLVMConversion.cpp`, keeps `cuf.stream_cast` and `cuf.device_address` legal for later lowering, coordinates with `CUFDeviceGlobal.cpp` through registered-global detection, and calls CUDA runtime APIs for transfers and descriptor synchronization.

## Risks
Data layout is dereferenced without checking the optional result. Unsupported transfer kinds emit an error but do not immediately return. Raw transfer byte-size computation for derived types depends on type conversion and data layout. Constants are materialized into temporaries for descriptor calls, and i1 logical constants require destination-type coercion. Device-context detection differs slightly from allocation conversion because it includes OpenACC offload regions. The two-phase conversion target is mutated between conversions, so legality assumptions are order-sensitive.

## Test/Build Signals
Tests should cover all transfer directions; raw scalar, array, derived, descriptor, global descriptor, and constant-to-array transfers; kernel launch grid/block/cluster/stream paths; registered global descriptor substitution; descriptor sync; device-context declare behavior; OpenACC device contexts; and partial conversion failures. Build signals include CUDA runtime calls, FIR/HLFIR/CUF dialects, GPU dialect, OpenACC dialect, and FIR type-conversion libraries.

# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/CUDA/CUFGPUToLLVMConversion.cpp

## Purpose
`CUFGPUToLLVMConversion.cpp` lowers CUDA Fortran-specific GPU launch and shared-memory operations to LLVM dialect runtime calls and pointer arithmetic. It is the CUF-specific bridge from GPU dialect launch operations to CUDA runtime launch interfaces.

## Important APIs/Data Structures
The pass is `CUFGPUToLLVMConversion`, and reusable pattern registration is `cuf::populateCUFGPUToLLVMConversionPatterns`. Patterns include `GPULaunchKernelConversion`, `CUFSharedMemoryOpConversion`, and `CUFStreamCastConversion`. The helper `createKernelArgArray` uses `LLVMTypeConverter::promoteOperands` to flatten kernel arguments and build the CUDA `kernelParams` pointer array.

## Control Flow
The pass obtains data layout, creates an `LLVMTypeConverter`, installs CUF patterns, marks CUF-attributed `gpu.launch_func` dynamically illegal, marks `cuf.shared_memory` illegal, and applies partial conversion. Kernel launch conversion builds dynamic shared-memory size, flattens kernel operands, resolves the kernel function address, declares and calls `CUFLaunchKernel`, `CUFLaunchCooperativeKernel`, or `CUFLaunchClusterKernel`, handles a single optional stream dependency, and erases the launch op. Shared-memory conversion finds the function-specific shared global, casts from NVVM shared address space, applies the computed byte offset, and replaces the op. Stream casts are erased to their operand.

## Dependencies
The file depends on CUF common helpers, FIR LLVM type conversion, data layout, CUF ops, CUDA runtime names, MLIR LLVM conversion patterns, DLTI, GPU, NVVM, LLVM dialect, dialect conversion, and LLVM formatting support.

## Integration Points
It consumes `gpu.launch_func` operations created by `CUFOpConversion.cpp` and `cuf.shared_memory` globals/offsets prepared by `CUFComputeSharedMemoryOffsetsAndSize.cpp`. It also relies on runtime function names and later LLVM lowering to link CUDA launch wrappers.

## Risks
Only launches with CUF procedure attributes are converted; missing attributes leave launch ops legal for other pipelines. Async dependencies must contain exactly one stream or conversion fails. Missing shared-memory globals emit an error but the pattern continues to build from an empty value path. Data layout is dereferenced without an explicit optional check. Kernel argument flattening must stay consistent with device-side GPU-to-NVVM lowering.

## Test/Build Signals
Tests should cover ordinary, cooperative grid-global, and cluster launches; no dynamic shared memory versus explicit dynamic bytes; no stream and one stream dependency; rejection of multiple async dependencies; argument flattening for scalar and descriptor-like operands; shared static and dynamic memory address formation; and missing shared global diagnostics. Build signals include LLVM conversion, GPU/NVVM dialects, CUF runtime symbols, and FIR type conversion.

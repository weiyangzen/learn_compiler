# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/CUDA/CUFComputeSharedMemoryOffsetsAndSize.cpp

## Purpose
`CUFComputeSharedMemoryOffsetsAndSize.cpp` computes offsets, alignments, and backing globals for `cuf.shared_memory` operations inside GPU functions. It distinguishes static shared memory from dynamic shared memory and annotates shared-memory operations accordingly.

## Important APIs/Data Structures
The pass is `CUFComputeSharedMemoryOffsetsAndSize`. Helpers include `isAssumedSize` and `createSharedMemoryGlobal`. It creates `fir::GlobalOp` objects with CUF `Shared` data attributes and names based on the GPU function name plus `cudaSharedMemSuffix` and optional bind name.

## Control Flow
`runOnOperation` obtains the GPU module, data layout, kind mapping, and basic types. For each `gpu.func`, it walks nested `cuf::SharedMemoryOp`s. Dynamic-size shared variables receive sequential offsets based on element size and extents, with assumed-size or first dynamic variable starting at zero; maximum alignment is tracked. Static shared variables get an internal shared global, zero offset, alignment, and `is_static` set. If any dynamic shared variables exist, the pass creates an external dynamic shared global for the function.

## Dependencies
The file depends on CUF common builders, FIRBuilder, FIR type and attribute support, data layout, GPU and LLVM dialects, CUDA registration constants, and Flang runtime entry-name headers. Size and alignment calculation depend on MLIR data layout and `fir::getTypeSizeAndAlignmentOrCrash`.

## Integration Points
The globals created here are later consumed by `CUFGPUToLLVMConversion.cpp`, which resolves `cuf.shared_memory` to the corresponding global address plus offset. Kernel launch lowering must pass enough dynamic shared-memory bytes for dynamic shared memory users.

## Risks
The local `sharedMemSize` variable is initialized to zero and not visibly updated while dynamic offsets are accumulated in `crtDynOffset`; this makes the created dynamic shared global type size suspiciously zero in this snapshot. Missing data layout emits an error but does not return before `*dl` use. Offset assignment uses i32 conversions, so very large dynamic shared allocations may need scrutiny. Assumed-size dynamic memory resets offset to zero, which can overlap with following dynamic variables.

## Test/Build Signals
Tests should verify static shared global names, data attributes, alignment, dynamic offset sequencing, assumed-size behavior, nested shared-memory ops inside parallel regions, and later address resolution by GPU-to-LLVM conversion. Build signals require CUF, FIR, GPU, LLVM, and data-layout support.

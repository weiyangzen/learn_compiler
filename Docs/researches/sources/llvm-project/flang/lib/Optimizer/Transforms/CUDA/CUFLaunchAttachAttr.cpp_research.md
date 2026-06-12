# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/CUDA/CUFLaunchAttachAttr.cpp

## Purpose
`CUFLaunchAttachAttr.cpp` attaches CUDA Fortran procedure attributes to `gpu.launch_func` operations whose kernel names follow the CUDA Fortran kernel naming convention.

## Important APIs/Data Structures
The pass is `CUFLaunchAttachAttr`. The rewrite pattern `CUFGPUAttachAttrPattern` sets `cuf::getProcAttrName()` to `cuf::ProcAttribute::Global`. The filename-local naming heuristic is `cudaKernelInfix = "_cufk_"`.

## Control Flow
The pass builds a conversion target where `gpu.launch_func` is dynamically legal if its kernel name does not contain `_cufk_`, or if it already has a CUF procedure attribute. Matching CUDA Fortran launches without the attribute are rewritten by setting the Global proc attribute. Partial conversion failure emits "Pattern conversion failed" and signals pass failure.

## Dependencies
The file depends on CUF dialect attributes, FIR op support headers, MLIR GPU dialect, pass infrastructure, and dialect conversion.

## Integration Points
This pass repairs or annotates GPU launch operations before `CUFGPUToLLVMConversion.cpp`, whose launch conversion only handles `gpu.launch_func` operations carrying CUF procedure attributes.

## Risks
The heuristic depends on `_cufk_` appearing in the kernel symbol name. Renaming kernels or changing name mangling can skip annotation. The pattern always sets `Global`, so it does not infer grid-global/cooperative launch semantics.

## Test/Build Signals
Tests should cover launches with `_cufk_` and no attribute, launches already carrying an attribute, non-CUF launches, and conversion failure if a matching launch cannot be rewritten. Build signals are CUF attribute and GPU dialect availability.

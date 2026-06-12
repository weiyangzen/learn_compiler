# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/CUDA/CUFAllocationConversion.cpp

## Purpose
`CUFAllocationConversion.cpp` lowers CUDA Fortran allocation and deallocation operations to FIR allocation operations in device context or to CUDA/Fortran runtime calls in host context.

## Important APIs/Data Structures
The pass is `CUFAllocationConversion`, and pattern population is exposed through `cuf::populateCUFAllocationConversionPatterns`. Rewrite patterns are `CUFAllocOpConversion`, `CUFFreeOpConversion`, `CUFAllocateOpConversion`, and `CUFDeallocateOpConversion`. Helpers include `isPinned`, `getMemType`, `inDeviceContext`, and templated `convertOpToCall`.

## Control Flow
`runOnOperation` requires a module, builds a symbol table, obtains data layout, creates an `LLVMTypeConverter`, marks FIR/arith/GPU legal, keeps `cuf.stream_cast` legal, populates patterns, and applies partial conversion. `cuf.alloc` in device context becomes `fir.alloca`; host allocations compute byte size from scalar, sequence, derived, character, or descriptor types and call `CUFMemAlloc` or `CUFAllocDescriptor`. `cuf.free` erases in device context or calls `CUFMemFree`/`CUFFreeDescriptor`. Higher-level allocate/deallocate ops choose pointer versus allocatable, source versus no-source, and synchronized double-descriptor runtime entry points.

## Dependencies
The file depends on CUF ops, FIRBuilder, CUDA runtime builder helpers, FIR codegen type conversion, data layout, HLFIR ops, CUDA memory/descriptor/pointer runtime headers, standard allocatable/pointer runtime headers, and dialect conversion.

## Integration Points
This pass is part of the CUF lowering pipeline before final FIR/LLVM lowering. It is also used as a library of patterns by other conversion pipelines through `populateCUFAllocationConversionPatterns`.

## Risks
`runOnOperation` dereferences `*dl` without checking the optional result. Unsupported `cuf.alloc` element types emit an error but do not immediately stop before subsequent code paths. Device-context detection treats host-device procedures as host for allocation conversion, which is a semantic choice worth preserving in tests. Runtime call argument positions are sensitive to exact runtime function signatures, especially source-line and source-file parameters.

## Test/Build Signals
Tests should cover scalar, fixed and dynamic arrays, derived types, characters, descriptors, device-context allocation/free, host allocation/free memory attributes, pinned/managed/unified/device memory types, allocate/deallocate with source, stream, stat, errmsg, pinned, device-source, pointer versus allocatable, and double-descriptor synchronization. Build signals include CUDA runtime symbols and FIR type-converter/data-layout support.

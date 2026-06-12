# Research: sources/llvm-project/flang/lib/Optimizer/CodeGen/CodeGen.cpp

## Purpose

`CodeGen.cpp` is the main FIR-to-LLVM lowering implementation for Flang. It defines the `FIRToLLVMLowering` pass, the `LLVMIRLoweringPass`, and the bulk of the dialect conversion patterns that rewrite FIR and FIR codegen dialect operations into MLIR LLVM dialect operations. The file is responsible for descriptor construction and inquiry, allocation lowering, address arithmetic, aggregate operations, globals, calls, loads/stores, control-flow selects, complex arithmetic, logical operations, and pass-level integration with non-FIR MLIR conversions.

## Important APIs and Data Structures

- Pass entry points: `fir::createFIRToLLVMPass()`, `fir::createFIRToLLVMPass(FIRToLLVMPassOptions)`, `fir::createLLVMDialectToLLVMPass()`, and `fir::populateFIRToLLVMConversionPatterns()`.
- Pass classes: `FIRToLLVMLowering` performs the full conversion pipeline; `LLVMIRLoweringPass` translates LLVM dialect MLIR to LLVM IR through `mlir::translateModuleToLLVMIR`.
- Pattern base usage: most conversions derive from `fir::FIROpConversion<T>` or `fir::FIROpAndTypeConversion<T>`, using the shared FIR `LLVMTypeConverter`.
- Descriptor helpers: `EmboxCommonConversion`, `populateDescriptor()`, `consDescriptorPrefix()`, `insertField()`, `insertBaseAddress()`, dimension insertors, `getTypeDescriptor()`, and CUF descriptor allocation helpers.
- Address and aggregate helpers: `ValueOpCommon`, `convertSubcomponentIndices()`, `genBoxOffsetGep()`, `genTypeStrideInBytes()`, `replaceWithAddrOfOrASCast()`, `getMalloc()`, and `getFree()`.
- Conversion patterns cover FIR operations including `fir.alloca`, `fir.allocmem`, `fir.freemem`, `fir.address_of`, `fir.call`, `fir.convert`, `fir.embox`, `fircg.xembox`, `fircg.xrebox`, `fircg.xarray_coor`, `fir.coordinate_of`, `fir.global`, `fir.load`, `fir.store`, `fir.copy`, `fir.select_case`, `fir.select`, `fir.select_rank`, complex arithmetic ops, logical ops, optional-presence ops, and dead shape/slice marker ops.

## Control Flow

`FIRToLLVMLowering::runOnOperation()` first applies forced target metadata and data layout options to the module. It then runs a nested math/complex conversion pipeline before the full dialect conversion, choosing ROCDL/NVVM lowering for GPU triples and libm lowering for non-GPU targets. After ensuring an MLIR data layout exists, it builds a `fir::LLVMTypeConverter`, populates FIR, Func, OpenMP, Arith, ControlFlow, Math, Complex, Index, Vector, and UB conversion patterns, adds Flang-specific OpenMP overrides, configures a conversion target, and calls `applyFullConversion`. On platforms that support COMDAT, it runs LLVM's add-comdats pass after conversion.

Individual patterns follow the MLIR dialect conversion model: read converted operands from the adaptor, compute converted result types through the type converter, emit LLVM dialect operations, and replace or erase the original FIR op. Descriptor-related conversions are the most layered path: `fir.embox`, `fircg.xembox`, and `fircg.xrebox` build descriptor prefixes, compute element size/type codes and type descriptors, fill dimension triples, adjust base addresses for slices/subcomponents/substrings, place descriptor values in memory when needed, and preserve CUDA/OpenMP device allocation constraints. Loads and stores of `fir.box` use descriptor-size computation plus `llvm.memcpy`, while ordinary loads and stores map directly to `llvm.load` and `llvm.store`.

Control-flow conversions rewrite FIR selects into LLVM branch, conditional branch, or switch operations while converting successor block signatures. Aggregate conversions reverse array indices from FIR's column-major model to LLVM's row-major aggregate layout. Global conversion creates `llvm.mlir.global`, inlines the FIR initializer region, folds full-range aggregate initialization where possible, handles CUDA address-space attributes, preserves selected attributes/debug metadata, and adds COMDAT selectors when appropriate.

## Dependencies

The file depends on Flang optimizer headers for FIR dialect ops/types/attributes, FIRCG ops, `FIRBuilder`, CUF support, internal names, runtime descriptor constants, type codes, data layout support, `TypeConverter`, `FIROpPatterns`, `CodeGenOpenMP`, and `LLVMInsertChainFolder`. It also depends heavily on MLIR conversion infrastructure and dialects: LLVM, Func, OpenMP, OpenACC, GPU, Arith, ControlFlow, Math, Complex, Index, Vector, UB, DLTI, and LLVM IR translation. Runtime ABI dependencies include ISO C descriptor constants, CUDA descriptor/memory runtime names, allocator registry constants, and Fortran runtime type-info naming.

## Integration Points

This file is the central integration point between FIR/FIRCG and LLVM dialect lowering. `populateFIRToLLVMConversionPatterns()` is consumed by the pass and may also be reused by tests or pipelines that assemble conversion patterns manually. `FIRToLLVMLowering` composes the FIR-specific patterns with upstream MLIR conversions, then declares LLVM, OpenMP, OpenACC, GPU, and `ModuleOp` legality. It calls `fir::populateOpenMPFIRToLLVMConversionPatterns()` from `CodeGenOpenMP.cpp` so OpenMP operations containing FIR-specific types are handled consistently.

Descriptor layout integration is shared with `FIROpPatterns.cpp` through `ConvertFIRToLLVMPattern` helpers and runtime descriptor field constants. Constant aggregate folding integrates with `LLVMInsertChainFolder.cpp` through `fir::tryFoldingLLVMInsertChain()` in the `fir.insert_on_range` lowering. CUDA Fortran paths integrate with GPU modules, NVVM address spaces, CUF runtime calls, and device-accessible descriptor allocation.

## Risks

Descriptor layout is ABI-sensitive: field positions, rank-dependent descriptor sizes, addendum flags, allocator bits, type descriptors, and dimension triples must match the runtime CFI descriptor contract. Address arithmetic must preserve FIR column-major semantics while generating LLVM row-major GEP indices; mistakes affect array elements, sections, substrings, and derived-type components. Several paths explicitly remain unsupported or fatal, including procedure boxes, `fir.global_len`, `fir.len_param_index`, `fir.end`, character `select_case`, derived types with length parameters in multiple descriptor/allocation paths, and some nested/dynamic component cases.

Data layout and address spaces are another high-risk area. Stack allocation address spaces may differ from program address spaces, globals may live in CUDA/NVVM address spaces, and descriptors used by GPU launches may require CUF-managed allocation. Type conversion must also preserve call attributes, byval/sret types, TBAA tags, debug metadata, fastmath flags, volatile access, access groups, and memory effects. Since the pass applies full conversion, any missing legality or pattern coverage becomes a pass failure.

## Test and Build Signals

Build signals include successful compilation of Flang CodeGen with all referenced MLIR/Flang dialect headers and generated pass declarations. Conversion tests should cover FIR-to-LLVM lowering for scalar conversions, logical normalization, complex arithmetic, alloc/free declarations, globals and initializers, descriptor creation/inquiry, `fir.box` load/store memcpy, array coordinate lowering, reboxing/slicing, OpenMP/FIR interop, CUDA address-space globals, and target-specific math lowering for host, NVPTX, and AMDGCN triples. Negative or TODO-sensitive tests should confirm unsupported forms fail clearly rather than generating malformed LLVM dialect. End-to-end signals are successful `applyFullConversion`, valid LLVM dialect IR, successful `translateModuleToLLVMIR`, and runtime-compatible Fortran behavior for arrays, descriptors, optional arguments, polymorphic values, and GPU data.

# Research: sources/llvm-project/flang/include/flang/Optimizer/Support/DataLayout.h

## Purpose
`DataLayout.h` declares helpers for translating LLVM data layouts into MLIR DLTI layout attributes and retrieving an `mlir::DataLayout` from Flang modules.

## Important APIs/data structures
APIs include overloaded `setMLIRDataLayout` for `mlir::ModuleOp` and `mlir::gpu::GPUModuleOp`, overloaded `setMLIRDataLayoutFromAttributes`, and overloaded `getOrSetMLIRDataLayout`. The retrieval APIs return `std::optional<mlir::DataLayout>`.

## Control flow
Clients set DLTI and `llvm.data_layout` attributes from an LLVM data layout, or recover/build MLIR data layout information from module attributes. If no layout is present, helpers can either create a default layout when allowed or return no value.

## Dependencies
The header depends on MLIR data layout interfaces and forward declarations for module, GPU module, and LLVM data layout types.

## Integration points
Codegen, GPU/CUDA paths, and memory layout-sensitive conversions use these helpers to ensure MLIR and LLVM agree on sizes and alignments.

## Risks
Default layouts can hide missing target information. Mismatched module and GPU module layouts can miscompute descriptor sizes, offsets, or runtime ABI interactions.

## Test/build signals
Tests should verify DLTI and `llvm.data_layout` attributes are set and replaced correctly on host and GPU modules, and that conversions using data layout compute expected sizes.

# Research: sources/llvm-project/flang/lib/Optimizer/Support/DataLayout.cpp

## Purpose

`DataLayout.cpp` provides FIR support helpers for setting and retrieving MLIR data layouts on `mlir::ModuleOp` and `mlir::gpu::GPUModuleOp`. It bridges LLVM `DataLayout` strings and MLIR DLTI layout specs.

## Important APIs and Data Structures

- `fir::support::setMLIRDataLayout(ModuleOp, const llvm::DataLayout &)` and the GPU module overload attach LLVM and DLTI data layout attributes.
- `fir::support::setMLIRDataLayoutFromAttributes(ModuleOp, bool)` and the GPU overload derive DLTI layout from an existing LLVM data-layout string or an allowed default.
- `fir::support::getOrSetMLIRDataLayout(ModuleOp, bool)` and the GPU overload return an `mlir::DataLayout` if one is available or can be created.
- Internal templates `setDataLayout()`, `setDataLayoutFromAttributes()`, and `getOrSetDataLayout()` share behavior across module op types.

## Control Flow

Setting a layout writes both the LLVM dialect data-layout string attribute and the DLTI data-layout spec translated from LLVM. Retrieval first tries to populate a missing DLTI spec from existing attributes. If no layout exists and defaults are not allowed, non-GPU modules return `std::nullopt`; GPU modules may still construct a layout object through MLIR.

## Dependencies

The file depends on FIR support headers, FIR context support, fatal-error support, MLIR DLTI, GPU and LLVM dialects, MLIR data-layout interfaces, LLVM data layout, target registry, target select, and target machine headers.

## Integration Points

FIR codegen and optimization passes use these helpers when type sizes, alignments, or LLVM lowering options require a valid MLIR data layout. `AddAliasTags.cpp` depends on `getOrSetMLIRDataLayout()` before computing TBAA layout information.

## Risks

Passes that require concrete size/alignment information can fail if a module lacks layout information and defaults are disallowed. Keeping LLVM string and DLTI attributes consistent is essential; stale one-sided updates would confuse consumers using different layout APIs. GPU module behavior differs slightly and must be tested separately.

## Test and Build Signals

Build signals include successful linkage with MLIR DLTI/GPU/LLVM dialects and LLVM target libraries. Tests should cover explicit LLVM data-layout strings, generated DLTI specs, default layout creation, no-default `std::nullopt` behavior, GPU module overloads, and consumers computing type sizes from the resulting `mlir::DataLayout`.

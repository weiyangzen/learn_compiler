# Research: sources/llvm-project/flang/lib/Optimizer/Support/Utils.cpp

## Purpose

`Utils.cpp` implements miscellaneous FIR optimizer support routines for type-info lookup, component metadata queries, LLVM constant/index helpers, allocation scaling, integer casts, allocation-result detection, and user-presentable function names.

## Important APIs and Data Structures

- `lookupTypeInfoOp(RecordType, ModuleOp, SymbolTable *)` and `lookupTypeInfoOp(StringRef, ModuleOp, SymbolTable *)` find `fir.type_info` symbols.
- `getComponentLowerBoundsIfNonDefault()` retrieves component lower-bound metadata.
- `isRecordWithFinalRoutine()` reports whether a record type has finalization metadata.
- `genConstantIndex()` creates an LLVM dialect integer constant.
- `computeElementDistance()` computes ABI-aligned element byte distance from data layout.
- `genAllocationScaleSize()` computes constant scaling for FIR sequence allocations.
- `integerCast()` emits or folds LLVM truncation/sign-extension.
- `isNewAllocationResult()` recognizes result values with allocate memory effects.
- `getPresentableFunctionName()` reconstructs a user-facing function name.

## Control Flow

Type-info lookup strips FIR type conversion suffixes before symbol lookup. Metadata queries inspect `fir.type_info` component operations. Numeric helpers use MLIR/LLVM data layout and conversion rewriters to create constants and casts. Allocation detection scans memory effects for an `Allocate` effect tied to the result. Function-name presentation uses bind(C) or internal-name attributes where available, then deconstructs FIR uniqued names.

## Dependencies

The file depends on FIR ops, FIR types, FIR internal-name utilities, LLVM dialect operations, MLIR conversion rewriters, data layout, memory effect interfaces, and function operation interfaces.

## Integration Points

These helpers are shared by FIR-to-LLVM conversion, allocation lowering, metadata consumers, diagnostics/profiling output, and passes that need type descriptor or finalization information. `NameUniquer` integration keeps user-facing reporting aligned with Flang mangling rules.

## Risks

Missing type-info symbols return empty/unknown optionals, so callers must handle absent metadata. Allocation scaling only accounts for constant sequence extents after constant rows. `integerCast()` uses sign extension for widening; callers requiring zero extension must not reuse it blindly. Presentable names depend on name-conversion attributes being preserved.

## Test and Build Signals

Build signals include successful linkage with FIR ops and LLVM dialect utilities. Tests should cover type-info lookup with converted record names, component lower bounds, final-routine flags, element distance alignment, allocation scaling for sequence types, folded and non-folded integer casts, memory-effect allocation detection, and presentable names for main program, bind(C), internal, and uniqued functions.

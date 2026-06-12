# Research: sources/llvm-project/flang/lib/Optimizer/OpenACC/Analysis/FIROpenACCSupportAnalysis.cpp

## Purpose

This file implements FIR-specific behavior for OpenACC support analysis. It adapts generic MLIR OpenACC support checks to Flang FIR/HLFIR concepts such as Fortran variable names, recipe naming, FIR runtime functions, CUF procedure attributes, and `fir.logical` value capture.

## Important APIs/Data Structures

- `fir::acc::FIROpenACCSupportAnalysis::getVariableName` returns a demangled-preferred variable name through `fir::acc::getVariableName`.
- `getRecipeName` delegates OpenACC recipe naming to `fir::acc::getRecipeName`, using recipe kind, type, and variable value.
- `emitNYI` reports a not-yet-implemented condition through Flang's `TODO` mechanism and returns an MLIR diagnostic for interface completeness.
- `isValidSymbolUse` validates symbol references for OpenACC regions, first through generic `mlir::acc::isValidSymbolUse`, then through FIR-specific exceptions.
- `isValidValueUse` validates captured values, first through generic `mlir::acc::isValidValueUse`, then by accepting `fir::LogicalType` as a trivial by-value scalar.

## Control Flow

Symbol validation first calls the default MLIR OpenACC utility. If that succeeds, the defining operation is optionally returned to the caller and the symbol is accepted. If the default utility rejects the use and cannot identify a defining op, validation fails.

When a defining op is available, the FIR layer accepts two extra categories: operations marked with `fir.runtime`, and functions with a CUF procedure attribute whose value is not `Host`. Everything else remains invalid.

Value validation similarly layers FIR behavior after the generic OpenACC utility. A value already accepted by the base utility passes immediately. Otherwise, `fir.logical` is accepted because Flang treats it as a trivial scalar suitable for by-value use.

## Dependencies

The file includes the FIR OpenACC analysis declaration, Flang `TODO`, CUF procedure attributes, FIR type definitions, FIR OpenACC utilities, and MLIR OpenACC utilities. It uses `mlir::Location`, `mlir::Value`, `mlir::Region`, `mlir::Operation`, `mlir::SymbolRefAttr`, and MLIR diagnostic types.

## Integration Points

This class is the bridge between generic OpenACC analysis and FIR-specific IR. It lets OpenACC support checks recognize Flang runtime calls and CUDA Fortran device/global/host-device functions as valid symbols for offloaded regions.

The value-use override is important for regions that capture `fir.logical`; without it, generic OpenACC checks may reject a scalar representation that is normal in FIR.

## Risks

`emitNYI` invokes `TODO`, which is expected to be fatal or otherwise interrupting in many Flang flows. The fallback diagnostic return is for interface satisfaction, not normal recovery.

The symbol-use extension trusts the `fir.runtime` marker and non-host CUF procedure attributes. Incorrectly attached attributes could permit invalid symbol use in an OpenACC region. Conversely, missing attributes can cause valid device-side routines to be rejected.

## Test/Build Signals

Build signals include successful compilation against CUF attributes, FIR type support, and MLIR OpenACC utilities. Functional tests should exercise acceptance of generic OpenACC symbols, `fir.runtime` functions, CUF non-host procedures, rejection of host-only CUF procedures, and `fir.logical` value capture in OpenACC regions.

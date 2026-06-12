# Research: sources/llvm-project/flang/lib/Optimizer/OpenMP/Support/FIROpenMPAttributes.cpp

## Purpose

`FIROpenMPAttributes.cpp` attaches FIR-side attribute interface behavior for OpenMP-related FIR attributes. The implemented model covers `fir::OpenMPSafeTempArrayCopyAttr` through the `SafeTempArrayCopyAttrInterface`.

## Important APIs and Data Structures

- `FortranSafeTempArrayCopyAttrImpl` is a fallback model for `fir::SafeTempArrayCopyAttrInterface`.
- `isDynamicallySafe()` currently returns `false`.
- `genDynamicCheck()` and `registerTempDeallocation()` are declared interface methods but currently use `TODO()`.
- `registerExternalModel(DialectRegistry &)` attaches the model to `fir::OpenMPSafeTempArrayCopyAttr`.
- Public registration functions are `fir::omp::registerAttrsExtensions()` and `fir::omp::registerTransformationalAttrsDependentDialects()`.

## Control Flow

Registration adds a dialect extension that runs when the FIR dialect is loaded in an MLIR context. That extension attaches `FortranSafeTempArrayCopyAttrImpl` to `OpenMPSafeTempArrayCopyAttr`. The dependent-dialect registration hook currently registers nothing because the TODO methods do not create operations.

## Dependencies

The file depends on FIR builder utilities, FIR TODO diagnostics, FIR attributes, FIR dialect definitions, and the MLIR OpenMP dialect include. The implementation resides in namespace `fir::omp`.

## Integration Points

`RegisterOpenMPExtensions.cpp` calls `registerAttrsExtensions()` as part of `registerOpenMPExtensions()`. This allows optimizer users to query the safe temporary array copy interface on FIR OpenMP attributes once extensions are installed.

## Risks

The dynamic behavior is intentionally incomplete: dynamic checks and deallocation registration call `TODO()`. Any pass that assumes the attribute can produce runtime checks or cleanup will fail if these methods are reached. Returning `false` from `isDynamicallySafe()` keeps the model conservative but limits optimization.

## Test and Build Signals

Build signals include successful compilation with FIR attribute and dialect headers. Tests should verify that extension registration attaches the interface to `OpenMPSafeTempArrayCopyAttr`, that `isDynamicallySafe()` is conservative, and that paths requiring dynamic check generation are either avoided or produce the expected TODO diagnostic.

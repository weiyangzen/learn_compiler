# Research: sources/llvm-project/flang/lib/Optimizer/OpenACC/Support/FIROpenACCAttributes.cpp

## Purpose

This file implements external attribute interfaces promised by FIR dialect attributes related to OpenACC. In the current source, it provides a fallback model for `fir::OpenACCSafeTempArrayCopyAttr` implementing `fir::SafeTempArrayCopyAttrInterface`.

## Important APIs/Data Structures

- `FortranSafeTempArrayCopyAttrImpl` is a fallback model for `fir::SafeTempArrayCopyAttrInterface`.
- `isDynamicallySafe()` currently returns `false`, so the model does not claim dynamic safety by default.
- `genDynamicCheck(...)` is declared by the interface but currently calls `TODO` and returns `nullptr`.
- `registerTempDeallocation(...)` is also a `TODO`.
- `registerExternalModel` attaches the fallback implementation to `fir::OpenACCSafeTempArrayCopyAttr`.
- `registerAttrsExtensions` registers the model with an `mlir::DialectRegistry`.
- `registerTransformationalAttrsDependentDialects` gives the model a place to register dependent dialects; it is currently empty.

## Control Flow

Registration is registry-driven. `registerAttrsExtensions` calls `FortranSafeTempArrayCopyAttrImpl::registerExternalModel`, which adds a dialect extension for `fir::FIROpsDialect`. When that dialect is loaded in an MLIR context, the extension attaches `FortranSafeTempArrayCopyAttrImpl` to `fir::OpenACCSafeTempArrayCopyAttr`.

The interface methods themselves are minimal. Static safety is false, while dynamic checking and deallocation registration intentionally stop at `TODO`.

## Dependencies

The file depends on FIR builder support, Flang `TODO`, FIR attributes, the FIR dialect, and the MLIR OpenACC dialect headers. The actual fallback model is attached to a FIR attribute, not to an OpenACC operation.

## Integration Points

This file integrates FIR's OpenACC safe temporary array copy attribute with the generic interface machinery. Consumers can query the `SafeTempArrayCopyAttrInterface` on the attribute after the external model is registered.

It also participates in OpenACC extension registration through `registerAttrsExtensions` and the dependent-dialect hook.

## Risks

The current dynamic methods are unimplemented. Any path that requires generating a runtime safety check or registering temporary deallocation will hit `TODO`. Because `isDynamicallySafe` returns false, callers must not assume this attribute can prove safety dynamically.

Registration order is also important. If the external model registration is omitted from the dialect registry used by a tool or pass pipeline, interface queries on the attribute will fail or fall back to unavailable behavior.

## Test/Build Signals

Build coverage requires the FIR attribute and interface declarations to match this fallback model. Runtime tests should verify that extension registration attaches the model and that `isDynamicallySafe` reports false. Tests that attempt dynamic safety checks should currently expect a not-yet-implemented path rather than generated IR.

# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/Support.cpp

## Purpose

`Support.cpp` provides builder wrappers for miscellaneous runtime support routines, especially descriptor copying/updating and assumed-size descriptor queries.

## Important APIs and Data Structures

- A `getModel<Fortran::runtime::LowerBoundModifier>` specialization maps the runtime enum/storage type to an MLIR integer type with matching width.
- `fir::runtime::genCopyAndUpdateDescriptor` emits `CopyAndUpdateDescriptor(to, from, newDynamicType, newAttribute, newLowerBounds)`.
- `fir::runtime::genIsAssumedSize` emits `IsAssumedSize(box)` and returns the runtime boolean-like result.
- The descriptor arguments are MLIR values and runtime calls are represented as `mlir::func::FuncOp`.

## Control Flow

Descriptor copy/update resolves the runtime function, adapts arguments, annotates the first two function arguments with LLVM dialect `nocapture` if not already present, and emits the call. Assumed-size querying resolves the runtime function, adapts the descriptor argument, calls it, and returns the first result.

## Dependencies

The file depends on `Support.h`, `FIRBuilder.h`, `RTBuilder.h`, `flang/Runtime/support.h`, and the MLIR LLVM dialect for the `nocapture` argument attribute name.

## Integration Points

Descriptor manipulation in lowering can use this wrapper when a descriptor must be copied while changing dynamic type, attributes, or lower bounds. Assumed-size checks feed code paths that need to distinguish descriptor shape conventions at runtime. The `nocapture` attributes help downstream optimization and LLVM lowering reason about descriptor pointer arguments.

## Risks

The type model for `LowerBoundModifier` must match the runtime C++ type width. The `nocapture` annotation assumes the runtime does not retain the descriptor addresses; a runtime contract change would invalidate the optimization hint. Argument order must remain synchronized with `CopyAndUpdateDescriptor`.

## Test and Build Signals

Build signals include successful specialization use by `RTBuilder` and availability of LLVM dialect attributes. Test signals include IR checks for descriptor support calls, descriptor update execution tests covering lower-bound changes and dynamic type/attribute changes, and assumed-size query tests for assumed-size and non-assumed-size descriptors.

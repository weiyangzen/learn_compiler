# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/SafeTempArrayCopyAttrInterface.h

## Purpose
This header exposes generated C++ declarations for `SafeTempArrayCopyAttrInterface`, an attribute interface used to decide whether temporary Fortran array copies are safe and how to generate runtime checks or cleanup hooks.

## Important APIs/Data Structures
- The generated declarations are included from `flang/Optimizer/Dialect/SafeTempArrayCopyAttrInterface.h.inc`.
- `fir::FirOpBuilder` is forward-declared because interface methods generate FIR code through the builder.
- The paired `.td` file defines static interface methods for dynamic safety checks and temporary deallocation registration.

## Control Flow
The header has no explicit runtime control flow. Generated interface methods and concrete attribute implementations provide behavior at use sites such as array packing and unpacking.

## Dependencies
It includes FIR attributes, FIR types, MLIR builtin types, and MLIR op definitions. It depends on TableGen output from `SafeTempArrayCopyAttrInterface.td` and concrete attribute implementations that promise the interface.

## Integration Points
`fir.pack_array` and `fir.unpack_array` can carry arrays of attributes promising this interface through their `is_safe` attributes. Lowering or transformation code can query those attributes to emit dynamic predicates and deallocation-time checks around temporary array copies.

## Risks
The interface is only a contract; concrete attributes must implement the static methods correctly. Because the interface can generate FIR, it is sensitive to builder insertion points, location propagation, and array presence assumptions. Missing generated includes or mismatched method signatures break compilation.

## Test/Build Signals
Build signals include TableGen generation and compilation of this header with consumers. Behavioral tests should include `fir.pack_array`/`fir.unpack_array` with safe-temp attributes, generated dynamic safety predicates, and cleanup/deallocation hooks emitted by concrete attribute implementations.

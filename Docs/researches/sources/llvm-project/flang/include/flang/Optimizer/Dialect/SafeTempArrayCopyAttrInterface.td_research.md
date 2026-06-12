# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/SafeTempArrayCopyAttrInterface.td

## Purpose
This TableGen file defines the `SafeTempArrayCopyAttrInterface` and generic attribute constraints for attributes that describe safe creation and cleanup of temporary Fortran array copies. It supports dynamic checks for cases where copying may be unsafe, such as interactions with parallel or device execution contexts.

## Important APIs/Data Structures
- `SafeTempArrayCopyAttrInterface` is an `AttrInterface` in namespace `::fir`.
- `isDynamicallySafe()` returns whether a temporary array copy can be made safe by applying runtime checks.
- `genDynamicCheck(loc, builder, array)` generates FIR producing an `i1` value indicating whether creating the temporary copy is safe for the original array.
- `registerTempDeallocation(loc, builder, array, temp)` allows inserting FIR before optional copy-out and deallocation of an actually created temporary.
- `SafeTempArrayCopyAttr` is a confined generic attribute promising the interface.
- `SafeTempArrayCopyArrayAttr` and `NonEmptySafeTempArrayCopyArrayAttr` describe arrays of safe-temp attributes, with the latter requiring at least one element.

## Control Flow
The generated interface dispatches statically to concrete attribute implementations. `genDynamicCheck` participates in runtime control flow by producing a predicate value; `registerTempDeallocation` injects pre-deallocation code at the current builder insertion point.

## Dependencies
It includes `mlir/IR/OpBase.td`. The method signatures depend on MLIR locations/values and `fir::FirOpBuilder`, which is forward-declared in the header. Consumers rely on attributes that implement or promise the interface.

## Integration Points
`FIROps.td` imports this file and uses `NonEmptySafeTempArrayCopyArrayAttr` on `fir.pack_array` and `fir.unpack_array`. OpenMP/OpenACC or other dialect-specific attributes can implement the interface to prevent unsafe temporary copies or to add cleanup-time checks before deallocation.

## Risks
A promised interface without a working concrete implementation can fail at runtime or during code generation. Dynamic checks must be conservative: incorrectly returning true may allow unsafe temporary copies, while always returning false can inhibit profitable packing. The array attribute confinement requires non-empty lists where used, so parsers/verifiers should reject empty safety lists.

## Test/Build Signals
Build validation includes generated attribute-interface declarations and compilation of concrete attribute implementations. Behavioral tests should cover parsing attributes on pack/unpack ops, verifier rejection of empty arrays, dynamic predicate generation, and deallocation hook insertion in temporary array copy workflows.

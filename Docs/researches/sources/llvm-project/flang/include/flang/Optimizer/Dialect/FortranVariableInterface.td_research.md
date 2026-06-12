# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/FortranVariableInterface.td

## Purpose
This TableGen file defines FIR operation interfaces for operations that create, describe, or provide views of Fortran variables. The interfaces encode semantic properties such as base address, Fortran attributes, shape, type parameters, physical storage, and source/offset relationships for alias analysis.

## Important APIs/Data Structures
- `fir_FortranVariableOpInterface` provides `getBase`, `getFortranAttrs`, `getShape`, `getExplicitTypeParams`, and `setFortranAttrs` with default implementations based on common FIR operation accessors.
- Extra methods classify variables: element or sequence type, scalar element type, array status and rank, pointer/allocatable/optional/contiguous/parameter/host-associated/target/intent-in flags, Cray pointer/pointee flags, character and explicit character length, box value/address status, and internal-procedure capture status.
- `verifyDeclareLikeOpImpl(mlir::Value memRef)` is an interface helper for declare-like operation verification.
- `fir_FortranVariableStorageOpInterface` extends the variable interface with `getStorage()` and `getStorageOffset()` for raw physical storage layout, with a verifier hook.
- `fir_FortranObjectViewOpInterface` provides `getViewSource(mlir::OpResult)` and `getViewOffset(mlir::OpResult)` for operations whose results are memory views derived from operands.

## Control Flow
Generated interface methods mostly cast to the concrete operation and forward to generated operation accessors. Extra helper methods branch on FIR type predicates and bit-enum flags, using `unwrapRefType`, `unwrapPassByRefType`, `unwrapSequenceType`, `isBoxAddress`, and `isBoxAddressOrValue`. Storage and object-view verification are delegated to C++ verifier implementations.

## Dependencies
It includes `mlir/IR/OpBase.td`; the paired header brings in FIR attributes and types. The generated code depends on `fir::FortranVariableFlagsEnum`, `fir::FortranVariableFlagsAttr`, FIR type helpers, MLIR values, operands, results, and optional values.

## Integration Points
`fir.declare` attaches these interfaces so passes can reason about Fortran declarations independent of exact operation syntax. Alias analysis uses dummy-scope, target, pointer, storage, and object-view information. Debug and optimization passes use the variable flags and type parameters to preserve Fortran source semantics after transformations such as mem2reg or inlining.

## Risks
The default implementations assume concrete operations use names such as `getResult`, `getFortran_attrs`, `getShape`, `getTypeparams`, `getStorage`, and `getStorageOffset`. Flag queries are only as accurate as the producer's `fortran_attrs` attribute. Unknown rank returns an empty optional while scalars return zero, so callers must distinguish those cases. Incorrect storage offsets or view offsets can corrupt alias analysis and optimizations around COMMON, EQUIVALENCE, inlined dummy arguments, and derived object views.

## Test/Build Signals
Build validation is generated interface compilation and operation classes satisfying the expected accessors. Behavioral tests should cover `fir.declare` verification, variable flag queries, character explicit length handling, array rank behavior for known and unknown shape, storage offset edge cases, and alias-analysis tests for object views and dummy-scope based non-aliasing.

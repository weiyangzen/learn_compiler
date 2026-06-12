# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/FirAliasTagOpInterface.h

## Purpose
This header exposes the generated C++ declarations for `FirAliasTagOpInterface`, an operation interface for FIR memory operations that can carry alias-analysis metadata. It also declares the shared verifier hook used by the generated interface.

## Important APIs/Data Structures
- `fir::detail::verifyFirAliasTagOpInterface(mlir::Operation *op)` is the C++ verifier entry point referenced by the TableGen interface.
- The generated interface declarations are included from `flang/Optimizer/Dialect/FirAliasTagOpInterface.h.inc`.
- The interface contract itself is defined in the paired `.td` file and provides TBAA getter/setter behavior and accessed-operand discovery.

## Control Flow
There is no runtime control flow in this header beyond preprocessing and inclusion. The verifier declaration is resolved by implementation code elsewhere, and generated interface methods are emitted by TableGen into the included `.inc` file.

## Dependencies
The header includes MLIR operation definition and operation classes plus LLVM `LogicalResult`. It depends on generated TableGen output from `FirAliasTagOpInterface.td` and on implementation code that defines the verifier.

## Integration Points
Memory operations such as FIR loads/stores or other operations that attach the interface can use generated methods to read and write alias tags. FIR alias analysis and lowering can query the interface uniformly instead of hard-coding every operation class.

## Risks
The header assumes the generated `.inc` file is produced before C++ compilation. The verifier signature must remain synchronized with the TableGen `verify` clause. Operations promising the interface must provide the expected attributes and accessors, otherwise default implementations or verification will fail.

## Test/Build Signals
Build signals include successful TableGen generation and compilation of users including this header. Test signals should include verifier tests for operations with invalid alias-tag attributes and alias-analysis or lowering tests proving TBAA metadata is preserved on supported FIR memory operations.

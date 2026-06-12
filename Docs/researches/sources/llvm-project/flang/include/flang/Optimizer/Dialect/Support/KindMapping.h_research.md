# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/Support/KindMapping.h

## Purpose
`KindMapping.h` declares `fir::KindMapping`, the FIR bridge between Fortran front-end KIND values and backend LLVM/MLIR type facts. It centralizes how intrinsic Fortran character, integer, logical, real, and complex kinds are interpreted as bit widths, LLVM type IDs, floating semantics, and default kind choices.

## Important APIs/data structures
The main data structure is `fir::KindMapping`, with aliases `KindTy`, `Bitsize`, `LLVMTypeID`, and `MatchResult`. Constructors accept an `mlir::MLIRContext`, an encoded kind map string, and optional default-kind vectors or strings. Query APIs include `getCharacterBitsize`, `getIntegerBitsize`, `getLogicalBitsize`, `getRealBitsize`, `getRealTypeID`, `getComplexTypeID`, `getFloatSemantics`, `mapToString`, `defaultsToString`, and `toDefaultKinds`. Internally, it stores integer-like mappings in `intMap`, floating mappings in `floatMap`, and intrinsic defaults in `defaultMap`.

## Control flow
Construction parses command-line or explicit strings, validates default kind vectors, and fills dense maps keyed by intrinsic tag and kind. Later code performs direct lookups through the accessor methods. Bad mapping syntax is reported through `badMapString`, and invalid defaults flow through `setDefaultKinds`.

## Dependencies
This header depends on MLIR operation definitions, LLVM `DenseMap`, LLVM IR `Type::TypeID`, and `llvm::fltSemantics`. It is consumed by FIR dialect support and conversion code that needs stable kind-to-type translation.

## Integration points
`KindMapping` integrates with module/context-level FIR support, type conversion, runtime ABI lowering, and utilities that translate Fortran default kinds into optimizer behavior. Its string format is also a command-line and testing interface.

## Risks
Incorrect maps can silently select wrong ABI sizes or floating semantics. The encoded format must remain synchronized with supported LLVM floating types. Default-kind ordering is positional, so callers passing a malformed vector can corrupt all default intrinsic mappings.

## Test/build signals
Build coverage comes from any target including FIR support headers. Useful tests should exercise parsing, `mapToString`/`defaultsToString`, default kind overrides, and type conversion behavior for integer, logical, character, real, and complex kinds.

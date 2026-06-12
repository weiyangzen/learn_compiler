# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/FIROps.h

## Purpose

`FIROps.h` exposes generated FIR operation declarations and hand-written utilities used by FIR parsers, verifiers, builders, resources, and coordinate-index handling.

## Important APIs and Data Structures

Declared helpers include `buildCmpCOp`, `getCaseArgumentOffset`, `getForInductionVarOwner`, `isValidCaseAttr`, `parseCmpcOp`, `parseSelector`, `useStrictVolatileVerification`, `getNormalizedLowerBoundAttrName`, and `mayBeAbsentBox`. Resource types `DebuggingResource` and `VolatileMemoryResource` model non-addressable side-effect resources. `CoordinateIndicesAdaptor` merges static dense field indices and dynamic values into a single iterable `IntOrValue` sequence. `LocalitySpecifierOperands` groups locality private values and symbols.

## Control Flow

Generated operation classes are included first. `CoordinateIndicesAdaptor` iteration returns an integer attribute for static field indices and consumes dynamic values only when the sentinel `fir::CoordinateOp::kDynamicIndex` appears. Parser helper declarations support custom FIR operation syntax.

## Dependencies

The header depends on CUF attributes, FIR attributes/types/interfaces, alias-tag and Fortran-variable interfaces, safe temporary copy interfaces, MLIR arith/func/LLVM attributes, loop-like, side-effect, and view-like interfaces.

## Integration Points

This is the main FIR operation include for dialect implementation, lowering, analyses, and transformations. It connects generated ops with custom parsing, select-case handling, loop induction lookup, side-effect resources, and optional-box analysis.

## Risks

Coordinate index iteration must keep static and dynamic indices synchronized. Side-effect resources influence optimization legality. Parser helper behavior is textual IR surface. Volatile verification mode can affect accepted IR.

## Test/Build Signals

Build signals include generated `FIROps.h.inc` availability and compilation of all utility declarations. Test signals include FIR op parse/print and verifier tests, coordinate op tests with mixed static/dynamic indices, volatile memory effect tests, and optional-box analysis coverage.

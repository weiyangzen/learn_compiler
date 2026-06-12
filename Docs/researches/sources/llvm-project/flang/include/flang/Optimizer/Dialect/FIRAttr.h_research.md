# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/FIRAttr.h

## Purpose

`FIRAttr.h` declares FIR custom attributes and includes generated FIR enum/attribute definitions for use by FIR operations and parsers.

## Important APIs and Data Structures

Hand-written attributes include `ExactTypeAttr`, `SubclassAttr`, `MustBeHeapAttr`, select-case interval marker attributes, and `RealAttr`. The file also declares `parseFirAttribute` and `printFirAttribute`, includes generated `FIREnumAttr.h.inc` and `FIRAttr.h.inc`, and includes the safe temporary array copy attribute interface.

## Control Flow

Attribute construction uses static `get` methods. FIR dialect parsing dispatches to `parseFirAttribute`, and printing uses `printFirAttribute`. Generated attributes supply additional TableGen-defined behavior.

## Dependencies

Dependencies include MLIR OpenACC variable info, builtin attributes, dialect parser/printer forward declarations, generated FIR attr includes, and safe temporary array copy interfaces.

## Integration Points

FIR ops use these attributes for dynamic type tests, heap-allocation constraints, select case interval encoding, real constants, variable/procedure flags, reductions, locations, locality, inline hints, OpenACC/OpenMP temp safety, and USE rename metadata.

## Risks

Custom parser/printer behavior must stay compatible with generated definitions and textual IR. Real constant parsing works around MLIR defaults, so APFloat semantics must be preserved. Attribute names are serialized IR surface.

## Test/Build Signals

Build signals include generated include availability and dialect parser/printer compilation. Test signals include FIR attribute parse/print round trips, select-case lowering, real constant tests, and operation verification involving generated attributes.

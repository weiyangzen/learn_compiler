# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/FIRDialect.td

## Purpose

`FIRDialect.td` defines the core FIR MLIR dialect metadata, custom parser/printer hooks, dependent dialects, and dialect-level attribute names.

## Important APIs and Data Structures

It defines `FIROpsDialect` with name `fir`, C++ namespace `::fir`, custom type and attribute parser/printer behavior, constant materializer support, and dependencies on arith and LLVM dialects. Extra declarations register attributes, types, external op interfaces, and expose `getFirRuntimeAttrName` and `getFirCallMemoryAttrName`.

## Control Flow

TableGen generates FIR dialect declarations/definitions. At runtime, the dialect registers types, attributes, and external interfaces and uses custom parse/print methods for FIR-specific type and attribute syntax.

## Dependencies

It includes MLIR symbol, call, control-flow, infer-type, loop-like, and side-effect interfaces. It depends on arith for fast-math attributes and LLVM for TBAA tag types.

## Integration Points

`FIRDialect.h` includes generated output from this file. FIR ops, attrs, types, and CodeGen passes rely on the dialect's custom parsing and attribute names.

## Risks

Custom parser/printer behavior is textual IR surface. The `fir.llvm_memory` attribute is documented as short-lived before CodeGen; using it outside that context could confuse semantics. Dependent dialect changes affect MLIR context loading.

## Test/Build Signals

Build signals include successful dialect TableGen generation. Test signals include FIR dialect parse/print tests, constant materialization tests, and checks that runtime and call-memory attributes are understood by downstream passes.

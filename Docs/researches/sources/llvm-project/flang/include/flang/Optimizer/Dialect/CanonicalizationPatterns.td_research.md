# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/CanonicalizationPatterns.td

## Purpose

`CanonicalizationPatterns.td` defines declarative MLIR rewrite patterns for FIR canonicalization, primarily simplifying redundant `fir.convert` chains.

## Important APIs and Data Structures

It defines constraints such as `IdenticalTypePred`, `IntegerTypePred`, `IndexTypePred`, `MonotonicTypePred`, integer width predicates, and `PointerCompatiblePred`. Rewrite patterns include `ConvertConvertOptPattern`, index-specific convert collapse patterns, `RedundantConvertOptPattern`, integer extension/truncation combines, constant-to-index conversion forwarding, and `ChainedPointerConvertsPattern`.

## Control Flow

MLIR TableGen generates pattern code from the declarations. During canonicalization, matching `fir.convert` operation graphs are replaced with simpler conversions or original values when constraints prove equivalence.

## Dependencies

It includes MLIR op and pattern bases, arith ops, and FIR ops. Predicates reference FIR helper APIs such as `fir::isa_integer` and `fir::ConvertOp::isPointerCompatible`.

## Integration Points

CMake generates `CanonicalizationPatterns.inc`, which FIR dialect or operation implementations can include when registering canonicalization patterns.

## Risks

The monotonic-width and signedness predicates must be conservative to avoid changing truncation/extension semantics. Pointer compatibility rewrites must preserve address-space and FIR pointer-like distinctions. Constant forwarding assumes integer constants can be represented as index attributes.

## Test/Build Signals

Build signals include successful pattern generation. Test signals include canonicalization lit tests for redundant converts, nested integer/float conversions, index conversions, pointer-like conversions, and cases that must not rewrite.

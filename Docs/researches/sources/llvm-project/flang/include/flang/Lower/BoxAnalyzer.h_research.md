# Research: sources/llvm-project/flang/include/flang/Lower/BoxAnalyzer.h

## Purpose
This header analyzes semantic symbols to classify whether a box/descriptor needs static or dynamic size information, character length information, and array bounds/shape metadata. It supports lowering decisions for FIR box construction.

## Important APIs/Data Structures
`BoxAnalyzer` wraps a variant of classification structs such as `ScalarSym`, `ScalarStaticChar`, `ScalarDynamicChar`, `StaticArray`, `DynamicArray`, `StaticArrayStaticChar`, `StaticArrayDynamicChar`, `DynamicArrayStaticChar`, and `DynamicArrayDynamicChar`. Query APIs include `isTrivial`, `isChar`, `isArray`, `isStaticArray`, `isConstant`, `getCharLenConst`, `getCharLenExpr`, `lboundIsAllOnes`, `staticLBound`, `staticShape`, and `dynamicBound`.

## Control Flow
`analyze(sym)` ignores procedure pointers, checks whether the symbol is an array, determines whether bounds and extents are constant, then specializes for character length constant/expression/from-box cases. It computes static extents as `ubound - lbound + 1` clamped to zero and handles unknown extents for implied-shape constants or CUDA shared cases.

## Dependencies
The header depends on evaluate folding, lowering utilities, FIR types, FIR matcher support, semantic symbol/object details, array shape specs, and optional/variant support.

## Integration Points
Variable and descriptor lowering can use the classification to decide whether FIR types and boxes can encode static shape/length or must carry dynamic expressions/bounds. It also bridges semantic shape information into FIR sequence type choices.

## Risks
Several query methods call `llvm::report_fatal_error` if used with the wrong classification, so callers must check `isArray`, `isStaticArray`, or `isChar` first. Assumed-size, dynamic shape, character `PARAMETER` initialization, and CUDA shared implied shapes are special cases that can easily regress.

## Test/Build Signals
Tests should classify scalar, character, explicit-shape arrays, assumed-size arrays, dynamic-bound arrays, static/dynamic character lengths, parameter character lengths, and CUDA shared/implied-shape cases.

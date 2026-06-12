# Research: sources/llvm-project/flang/lib/Lower/VectorSubscripts.cpp

## Purpose

This file lowers Fortran designators containing vector subscripts into a `VectorSubscriptBox`, then provides iteration helpers that visit each referenced element. It is used when lowering contexts, such as input/output or elemental-style operations, need a workable FIR representation for array references whose subscripts include rank-one vector expressions.

## Important APIs/Data Structures

- `VectorSubscriptBoxBuilder` is the local builder that traverses `Fortran::evaluate` designators and records the lowered base, subscripts, component path, substring bounds, and element type.
- `VectorSubscriptBox::LoweredSubscript` variants represent scalar subscripts, `LoweredTriplet`, and `LoweredVectorSubscript`.
- `genVectorSubscriptBox` is the public entry point.
- `VectorSubscriptBox::loopOverElements` emits a `fir.do_loop` nest.
- `VectorSubscriptBox::loopOverElementsWhile` emits a `fir.iter_while` nest with a boolean-carried condition.
- `createSlice`, `genLoopBounds`, and `getElementAt` build FIR slice metadata, loop bounds, and element addresses.

## Control Flow

The builder unwraps a generic expression until it reaches a designator. It recursively visits data references, components, complex parts, substrings, and array references. The first ranked `ArrayRef` with a triplet or vector subscript becomes the lowered base via `AbstractConverter::genExprAddr`; its subscripts are converted into scalar values, triplets, or vector descriptors. Later scalar array refs are stored in the component path. Component and complex-part traversal appends field or part offsets to the component path, while substring traversal records lower and upper character bounds.

Iteration builds loop nests in column-major order by reversing the lowered subscripts and skipping pure scalar subscripts. Triplets loop over the base lower-bound-adjusted extent; vector subscripts loop from zero to vector size minus one. At each element, vector subscript values are loaded from the vector array, a `fir.array_coor` computes the element address, and character substring bounds are applied if present.

## Dependencies

The file depends on the lowering converter, lowering utility helpers like `ignoreEvConvert`, FIR builder helpers for shape, lower bounds, extents, array coordinates, character substrings, complex component typing, and evaluate/semantics expression classes.

## Integration Points

`genVectorSubscriptBox` integrates with lowering code that detects vector subscripts and needs to generate element-wise work. The resulting `VectorSubscriptBox` bridges front-end evaluate designators to FIR `slice`, `shape`, `array_coor`, loops, and `ExtendedValue` element views.

## Risks

The implementation assumes exactly one ranked array reference with vector subscripts, following Fortran constraint C925. Parent components, parameterized derived type field indexing, and coarray references are TODO/fatal paths. Triplet bound defaults rely on descriptor lower-bound and extent helpers; incorrect handling can shift indices. Character substring handling assumes the element is a `CharBoxValue`. Vector subscript values require addressable rank-one arrays and may expose issues if front-end conversion wrappers are not stripped.

## Test/Build Signals

Relevant tests should cover vector subscripts mixed with triplets and scalar subscripts, derived-type components, complex parts, substrings, omitted triplet bounds, negative or non-unit strides, and iter-while early-exit behavior. Build signals come from Flang lowering tests that produce `fir.slice`, `fir.array_coor`, and loop nests for vector-subscripted designators.

# Research: sources/llvm-project/flang/include/flang/Lower/ComponentPath.h

## Purpose
This header defines a helper for collecting and applying component and subscript paths while lowering front-end data reference trees into FIR/HLFIR coordinate and iteration constructs.

## Important APIs/Data Structures
`PathComponent` is a variant of array refs, components, complex parts, and implicit subscript markers. `ComponentPath` stores a reverse path, optional substring, prefix components, triplets, suffix components, an iteration-space transformation function `pc`, and an optional `ExtendRefFunc` for pointer/allocatable component dereferencing.

## Control Flow
Lowering builds a `ComponentPath` from expression tree traversal, then uses collected prefix/slice/suffix components and iteration-space transformations to generate pre-order coordinate arguments. `extendCoorRef` can be installed when a path crosses pointer or allocatable components and later applied to dereference the coordinate result.

## Dependencies
The header depends on lowering `IterationSpace`, LLVM small vectors, optional/function/variant support, FIR `ArrayLoadOp`, and evaluate `ArrayRef`/component-related types.

## Integration Points
Expression/designator lowering uses this helper to lower component access, array sections, implicit subscripts, substrings, complex parts, and nontrivial coordinate references. `isRankedArrayAccess()` identifies vector or ranked subscripts that affect slicing behavior.

## Risks
The class stores raw pointers to evaluate nodes, so the source expression tree must outlive the path. Applying prefix/suffix/trip components in the wrong order can generate invalid coordinates. Pointer/allocatable component dereference continuation must be reset or applied correctly to avoid stale access behavior.

## Test/Build Signals
Tests should cover scalar components, nested components, array sections, vector subscripts, substrings, complex parts, pointer/allocatable components, and implicit subscripted paths.

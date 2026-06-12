# Research: sources/llvm-project/flang/include/flang/Optimizer/Analysis/ArraySectionAnalyzer.h

## Purpose
`ArraySectionAnalyzer.h` declares Fortran-specific analysis for determining whether two HLFIR array designates represent identical, disjoint, or only non-partially-overlapping sections.

## Important APIs/Data Structures
- `SlicesOverlapKind` reports unknown, definitely identical, definitely disjoint, or either-identical-or-disjoint.
- `ValueEquivalenceCallback` lets callers provide extra SSA value equivalence knowledge.
- `analyze(ref1, ref2, callback)` compares two designate results.
- `isDesignatingArrayInOrder` checks whether a designate follows elemental iteration order.
- Private `SectionDesc` models a lower/upper/stride tuple and normalizes scalar/equal-bound/stride-one cases.

## Control Flow
Analysis reads section descriptors from designate operands, normalizes them, derives ordered bounds when stride sign is known, checks definite disjointness using constant/order reasoning, and checks identity using SSA equality or the optional equivalence callback.

## Dependencies
The header uses MLIR operation/value declarations, LLVM function references, and HLFIR `DesignateOp` and `ElementalOpInterface` declarations.

## Integration Points
FIR alias analysis or optimization passes can call this when generic alias analysis says references may alias but Fortran section structure can prove identical or disjoint slices. WHERE/elemental lowering can provide equivalence callbacks for values loaded in different regions.

## Risks
The analyzer is conservative; unknown stride sign or non-comparable values fall back to unknown. Incorrect equivalence callbacks can unsafely prove identity. Shape-equivalent but differently expressed sections require careful normalization.

## Test/Build Signals
Tests should cover scalar subscripts, triplets, equal lower/upper bounds, stride one, positive/negative/unknown strides, disjoint constant ranges, identical ranges via callback equivalence, and elemental in-order designations.

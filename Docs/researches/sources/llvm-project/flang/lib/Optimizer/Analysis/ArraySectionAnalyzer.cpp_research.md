# Research: sources/llvm-project/flang/lib/Optimizer/Analysis/ArraySectionAnalyzer.cpp

## Purpose

This file analyzes pairs of HLFIR array designators to determine whether their sections are definitely identical, definitely disjoint, either identical or disjoint, or unknown. It provides lightweight reasoning for array-section overlap and a helper to identify when a designator indexes an elemental operation in natural order.

## Important APIs/Data Structures

- `ArraySectionAnalyzer::SectionDesc` represents one dimension as lower bound/index, upper bound, and stride.
- `SectionDesc::normalize` canonicalizes scalar indices and unit strides.
- `readSectionDesc` decodes operands from `hlfir.designate` index lists using the `isTriplet` flags.
- `getOrderedBounds`, `areDisjointSections`, and `areIdenticalSections` compare section bounds.
- `ArraySectionAnalyzer::analyze` is the primary overlap classifier.
- `ArraySectionAnalyzer::isLess` recognizes simple constant and affine-less-than patterns.
- `isDesignatingArrayInOrder` checks whether a designator's indices match an `hlfir.elemental` operation's indices.

## Control Flow

`analyze` first handles identical SSA values, then requires both inputs to be `hlfir.designate` operations with the same memref and matching component, component shape, substring, complex part, and type parameter operands. It then walks each dimension, decodes the corresponding section descriptors, checks whether any dimension is provably disjoint, and tracks whether all triplets and scalar indices match. Identical triplets with differing scalar indices become `EitherIdenticalOrDisjoint`; mismatched triplets without a disjoint proof become `Unknown`.

For boxed arrays, `getDesignatorIndices` recognizes the pattern that adjusts one-based indices by descriptor lower bounds, rewrites those indices back to their one-based operands when all dimensions match the pattern, and otherwise returns the original indices.

## Dependencies

The file depends on FIR operations and support helpers, HLFIR operations, MLIR arithmetic operations, and LLVM debug output. It uses `fir::getIntIfConstant`, `fir::BoxDimsOp`, `fir::ConvertOp`, `hlfir::DesignateOp`, and `hlfir::ElementalOpInterface`.

## Integration Points

The analyzer is useful to transformations that need to reason about overlapping HLFIR designators, especially array assignments and elemental loops. The in-order helper integrates with HLFIR elemental transformations that need to know whether a designator directly follows elemental loop indices.

## Risks

The analysis is deliberately narrow. Different bases, different component metadata, non-constant stride signs, unrecognized arithmetic, or non-designate inputs all return unknown. The simple `isLess` matcher only proves a few positive-constant relations. Negative-stride handling depends on constant stride detection. The boxed lower-bound normalization requires every index to match the expected pattern before it rewrites any of them.

## Test/Build Signals

Tests should cover identical designators, disjoint constant sections, affine relations like `x:y` versus `y+c:z`, negative strides, scalar-index mismatches, triplet mismatches, boxed lower-bound-normalized indices, and elemental in-order detection. Build coverage is provided through the `FIRAnalysis` library and HLFIR optimization tests that call this analyzer.

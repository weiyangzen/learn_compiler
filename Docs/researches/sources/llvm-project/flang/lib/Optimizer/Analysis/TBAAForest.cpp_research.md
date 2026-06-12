# Research: sources/llvm-project/flang/lib/Optimizer/Analysis/TBAAForest.cpp

## Purpose

This file builds per-function LLVM TBAA attribute trees for FIR lowering and optimization. It creates root descriptors for any access, any data access, descriptor members, and named subtrees used to produce `mlir::LLVM::TBAATagAttr` metadata.

## Important APIs/Data Structures

- `fir::TBAATree::SubtreeState` stores an MLIR context, parent identifier, parent TBAA descriptor, and a cache of named subtrees.
- `SubtreeState::getTag(uniqueName)` creates a child descriptor under the subtree and returns a TBAA tag for it.
- `SubtreeState::getOrCreateNamedSubtree` caches and returns a nested subtree by `mlir::StringAttr`.
- `SubtreeState::getTag()` returns the subtree's own tag.
- `TBAATree::buildTree` creates the per-function root and top-level descriptors.
- `TBAATree` constructor initializes subtrees for target, global, allocated, dummy-argument, and direct data.

## Control Flow

`buildTree` derives a function-specific root identifier from the function name, creates an LLVM TBAA root attribute, then creates `any access`, `any data access`, and `descriptor member` type descriptors under that root. The constructor uses these descriptors to initialize stable top-level subtrees. Later users request subtree tags or named child subtrees, which are created lazily and cached.

## Dependencies

The file depends on `flang/Optimizer/Analysis/TBAAForest.h` for type definitions and on MLIR LLVM dialect attribute classes for `TBAARootAttr`, `TBAATypeDescriptorAttr`, `TBAAMemberAttr`, and `TBAATagAttr`.

## Integration Points

The tree is consumed by code that annotates LLVM dialect loads/stores with TBAA metadata after FIR lowering has enough source classification information. It complements alias analysis by providing metadata categories to LLVM-level optimization.

## Risks

TBAA identifiers are string-composed from parent identifiers and unique names, so naming stability matters for metadata consistency. Overly broad roots reduce optimization precision; overly narrow or incorrect tags can enable invalid alias assumptions. Function-specific roots intentionally isolate metadata per function, so cross-function assumptions should not be inferred from these tags.

## Test/Build Signals

Build coverage comes through `FIRAnalysis`. Tests should inspect LLVM dialect or generated LLVM IR metadata for expected TBAA roots, descriptor-member tags, and distinct categories for target, global, allocated, dummy-argument, and direct data accesses.

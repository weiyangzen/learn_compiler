# Research: sources/llvm-project/flang/include/flang/Optimizer/Analysis/TBAAForest.h

## Purpose
`TBAAForest.h` declares construction and caching of LLVM TBAA trees used by FIR/LLVM lowering, typically one tree per function or scope.

## Important APIs/Data Structures
- `TBAATree::SubtreeState` owns a parent descriptor and creates tags or named child subtrees.
- `TBAATree` contains subtrees for target data, global data, allocated data, dummy argument data, direct data, descriptor-member access, any data, and any access.
- `TBAATree::buildTree` creates the per-function tree.
- `TBAAForrest` caches trees keyed by MLIR function name or LLVM internal-name attributes.

## Control Flow
`TBAAForrest::getFuncTree` optionally collapses all functions to one tree, lazily builds missing trees, and returns cached entries. LLVM function lookup preserves the original internal function name when the external-name conversion pass has renamed symbols. Scoped lookups append a scope suffix to the function name.

## Dependencies
The header depends on FIR ops support, MLIR func and LLVM dialect attributes/ops/context, LLVM dense maps, and standard strings.

## Integration Points
Optimization and lowering passes use the forest to attach TBAA tags to loads/stores. The tree layout mirrors FIR alias categories, separating descriptors from data and separating dummy/global/allocated/target/direct data where legal.

## Risks
Misspelled `TBAAForrest` is the public class name and must remain consistent. Per-function versus shared-tree mode changes aliasing precision. Tags for POINTER/TARGET and dummy arguments must be conservative enough to respect Fortran aliasing.

## Test/Build Signals
Tests should inspect emitted LLVM TBAA metadata for function-specific roots, descriptor/member tags, dummy arguments, global/allocated/direct data, target/pointer data, renamed LLVM functions, and scoped inlining cases.

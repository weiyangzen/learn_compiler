# Research: sources/llvm-project/clang-tools-extra/clang-move/HelperDeclRefGraph.h

## Purpose
The header defines a reference graph abstraction for helper declarations involved in clang-move refactorings.

## Important APIs and Data Structures
`HelperDeclRefGraph` exposes `addEdge`, `getNode`, `getReachableNodes`, and `dump`. Nodes are `CallGraphNode`s owned by a `DenseMap<const Decl *, unique_ptr<CallGraphNode>>`. `HelperDeclRGBuilder` is a `MatchFinder::MatchCallback` with `getOutmostClassOrFunDecl`.

## Control Flow
The documented graph has edges from moved declarations, non-moved declarations, or helper declarations to helper declarations. The builder receives AST matches and constructs the graph incrementally.

## Dependencies
It depends on AST matchers, Clang `CallGraph`, LLVM `DenseSet`, and STL memory/vector.

## Integration Points
`ClangMoveTool` owns a builder and queries its graph during `onEndOfTranslationUnit` to determine used helpers after moving selected declarations.

## Risks
The graph is per translation unit and does not model cross-TU helper references. It uses raw AST declaration pointers and canonical declarations, so AST lifetime must outlive graph use.

## Test/Build Signals
Unit or lit tests should assert reachable-set behavior and integration with move decisions for helpers referenced by moved versus unmoved declarations.

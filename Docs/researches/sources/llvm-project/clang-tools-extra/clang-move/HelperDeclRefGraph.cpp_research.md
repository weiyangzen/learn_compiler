# Research: sources/llvm-project/clang-tools-extra/clang-move/HelperDeclRefGraph.cpp

## Purpose
This file implements the helper declaration reference graph used by clang-move to decide which helper declarations must move or remain.

## Important APIs and Data Structures
`HelperDeclRefGraph` owns `CallGraphNode`s in a dense map keyed by canonical `Decl *`. `HelperDeclRGBuilder` is an AST matcher callback that adds graph edges from caller declarations to referenced helper declarations/classes.

## Control Flow
`addEdge` ignores self-edges, inserts caller/callee nodes, and records a callee edge. `getReachableNodes` performs DFS from a root node. The builder handles matched `DeclRefExpr` nodes as helper function/variable uses and `CXXRecordDecl` nodes as helper class uses, normalizing caller/callee through `getOutmostClassOrFunDecl`.

## Dependencies
It depends on `HelperDeclRefGraph.h`, `Move.h`, Clang declarations, LLVM debug support, and Clang call graph nodes.

## Integration Points
`Move.cpp` registers matchers against the builder, then uses reachable nodes to filter helpers moved to the new cc file and helpers removed from the old cc file.

## Risks
Only matcher-discovered references become edges. The class collapses member declarations into the outer class, which is intentional but can over-approximate dependencies. Self-edge suppression hides static member definition self references.

## Test/Build Signals
Tests should verify direct and transitive helper reachability, class member collapsing, anonymous namespace helpers, static helpers, and unused helper pruning.

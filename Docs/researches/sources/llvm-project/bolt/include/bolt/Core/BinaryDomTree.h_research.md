# Research: sources/llvm-project/bolt/include/bolt/Core/BinaryDomTree.h

## Purpose
This header adapts LLVM dominator-tree infrastructure to BOLT binary CFGs. It defines dominator tree node and tree aliases for `BinaryBasicBlock` graphs and supplies graph traits for traversal.

## Important APIs/Data Structures
`BinaryDomTreeNode` aliases `DomTreeNodeBase<BinaryBasicBlock>`. `BinaryDominatorTree` aliases `DomTreeBase<BinaryBasicBlock>`. The file specializes `GraphTraits` for `BinaryDomTreeNode *`, `const BinaryDomTreeNode *`, and `BinaryDominatorTree *`.

## Control Flow
`BinaryFunction::constructDomTree` can build a `BinaryDominatorTree` over a function CFG. Once built, LLVM graph utilities can start at `DT->getRootNode()` and depth-first traverse dominator-tree nodes through the provided `GraphTraits`.

## Dependencies
The header depends on `BinaryBasicBlock.h` for CFG node type and `llvm/IR/Dominators.h` for generic dominator tree implementations and traversal helpers.

## Integration Points
`BinaryFunction` stores a `std::unique_ptr<BinaryDominatorTree>` and exposes `hasDomTree`, `getDomTree`, and `constructDomTree`. Analyses and passes that work on BOLT CFGs can use familiar LLVM dominator tree APIs.

## Risks
The dominator tree is only valid for the current CFG. CFG mutations after construction require recomputation. `GraphTraits<BinaryDominatorTree *>` assumes a root node exists; malformed or empty CFGs can invalidate that assumption.

## Test/Build Signals
Build signals are template instantiation and successful compilation of passes using BOLT dominator trees. Behavioral tests should build CFGs with branches and loops, construct dominator trees, and verify dominance relationships before and after CFG mutations.

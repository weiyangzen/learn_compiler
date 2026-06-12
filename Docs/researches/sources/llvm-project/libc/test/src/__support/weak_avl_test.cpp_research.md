# Research: sources/llvm-project/libc/test/src/__support/weak_avl_test.cpp

## Purpose
Tests the `WeakAVLNode<int>` intrusive tree implementation for insertion, search, deletion, and in-order traversal behavior.

## Important APIs/Data Structures
Uses `WeakAVLNode<int>`, `Node::find_or_insert`, `Node::find`, `Node::erase`, `Node::destroy`, `Node::walk`, `Node::WalkType`, and `cpp::optional<Node *>`. The local `Tree` wrapper owns the root and destroys it in the destructor.

## Control Flow
Insertion tests build trees with sequential, reversed, and strided permutations and validate a pure-insertion rank-difference invariant. Search tests probe existing and missing keys. Erase tests remove keys sequentially, reverse sequentially, and by stride. A structural-case test erases leaf, internal, and root nodes. Traversal test records in-order/leaf visits and checks sorted order.

## Dependencies
Includes libc optional support, `weak_avl.h`, and the unit-test framework.

## Integration Points
Protects an internal balanced-tree primitive that can support allocators or runtime metadata structures.

## Risks
The validator intentionally only applies after pure insertion because deletion can leave configurations it does not model. Other risks include duplicate insert behavior, root replacement during erase, and traversal callback ordering.

## Test/Build Signals
Passing signal is invariant preservation after insertion, successful emptying after erases, retained expected keys after structural deletion, and sorted traversal output.

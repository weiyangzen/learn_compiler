# Research: sources/llvm-project/libc/src/__support/freetrie.cpp

## Purpose
Implements removal and node replacement for `FreeTrie`, the large-block free-list trie.

## Important APIs/Data Structures
- `FreeTrie::remove(Node *node)` removes a node from its free list and adjusts trie links if the list head changes.
- `FreeTrie::replace_node(Node *node, Node *new_node)` rewires parent/root and child parent pointers.

## Control Flow
- Removal first pops the node from its same-size `FreeList`.
- If the free list becomes empty, an arbitrary leaf from the subtrie replaces the removed trie head.
- If a non-head node was removed, trie topology does not change.

## Dependencies
- Depends on `freetrie.h` and its `FreeList`/`Block` definitions.
- Uses assertions for topology invariants such as head-only trie links and parent-child consistency.

## Integration Points
- Called by `FreeStore` when a large free block is allocated or coalesced away.
- Preserves the invariant that only the head node of each same-size free list participates in the trie.

## Risks
- Tree/list role confusion is easy: non-head list nodes must not carry meaningful trie links.
- Replacing with an arbitrary leaf is valid only because child ranges do not depend on the node's own size.

## Test/Build Signals
- Tests should remove head/non-head nodes, singleton lists, singleton trie roots, and roots with both lower and upper descendants.
- Heap stress tests should validate parent pointers after repeated large allocations/frees.

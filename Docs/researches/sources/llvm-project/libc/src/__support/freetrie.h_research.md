# Research: sources/llvm-project/libc/src/__support/freetrie.h

## Purpose
Declares and partly implements `FreeTrie`, a Doug Lea malloc-style trie of free lists for best-fit large-block allocation.

## Important APIs/Data Structures
- `FreeTrie::Node` extends `FreeList::Node` with lower/upper child and parent links.
- `SizeRange` models power-of-two size ranges and provides lower/upper subdivision, max, and contains checks.
- `push`, `remove`, and `find_best_fit` are the trie operations.

## Control Flow
- Insertion descends by comparing the block size to lower/upper half ranges until it finds the same-size list or an empty slot.
- Nodes of the same size are stored in a `FreeList`; only the list head is connected to the trie.
- `find_best_fit` tracks the current best candidate and at most one deferred upper subtrie while searching lower ranges first.

## Dependencies
- Depends on `freelist.h`, allocator `Block`, placement new, and assertions.
- Requires `set_range` to be called with a power-of-two width before inserting out-of-default-range sizes.

## Integration Points
- Provides large-block indexing for `FreeStore` and therefore `FreeListHeap`.
- Optimizes implementation/code-size simplicity over balanced-tree runtime properties.

## Risks
- Range configuration and block size classification must agree with `FreeStore` or insert assertions will fire.
- The best-fit algorithm is invariant-heavy and should be protected by structural tests.
- The comment has a spelling typo (`continous`) but no behavior impact.

## Test/Build Signals
- Tests should cover exact fits, lower/upper traversal, deferred upper search, empty trie, out-of-range assertion, and multiple blocks of the same size.
- Allocator integration tests should compare selected block sizes with expected best-fit choices.

# Research: sources/llvm-project/libc/src/__support/freestore.h

## Purpose
Defines `FreeStore`, a best-fit free-block index combining small fixed-size lists and a large-block trie.

## Important APIs/Data Structures
- `set_range` configures the large trie size range while empty.
- `insert`, `remove`, and `remove_best_fit` manage free blocks.
- Private helpers classify blocks as too small, small-list eligible, or large-trie eligible.

## Control Flow
- Too-small blocks are ignored because they cannot hold free-list/trie nodes.
- Small blocks are bucketed by outer size into an array of `FreeList`s.
- Large blocks are managed by `FreeTrie`; best-fit search checks small lists first, then the trie.

## Dependencies
- Depends on `freetrie.h`, which brings in `freelist.h` and `block.h`.
- Uses alignment helpers and `cpp::array` through included allocator support.

## Integration Points
- Used by `FreeListHeap` as the allocator's free-block index.
- Separates small-block O(bucket count) scans from large-block logarithmic trie searches.

## Risks
- Small-list best-fit scans all buckets, which is simple but can become a cost if bucket count grows.
- Ignored too-small fragments are unavailable for future allocation and rely on block splitting policy to avoid waste.

## Test/Build Signals
- Tests should verify classification thresholds, exact bucket selection, removal from both data structures, and fallback to large trie.
- Heap fragmentation tests should observe best-fit behavior across mixed sizes.

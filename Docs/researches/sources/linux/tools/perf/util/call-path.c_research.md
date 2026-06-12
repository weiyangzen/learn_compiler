# Research: sources/linux/tools/perf/util/call-path.c

## Purpose
Implements allocation and lookup for a context-sensitive call path tree used by perf call-return/export logic.

## Important APIs/data structures
- `call_path_root__new()` initializes a root and block list.
- `call_path_root__free()` releases allocated blocks.
- `call_path__findnew()` finds or creates a child call path keyed by symbol pointer or IP.
- Internal block allocator stores `CALL_PATH_BLOCK_SIZE` nodes per block.

## Control flow
Nodes are allocated from block arrays, initialized with parent, symbol/IP, database id, and kernel flag. For non-root parents, lookup walks the parent's red-black tree ordered by symbol pointer then IP; missing nodes are inserted into that tree.

## Dependencies
Uses Linux rbtree/list/zalloc helpers, `call-path.h`, and symbol pointers from perf symbol infrastructure.

## Integration points
Used wherever perf needs to preserve calling context as a tree rather than a flat callchain.

## Risks
Ordering by raw symbol pointer is process-local and assumes stable symbol object addresses. Root creation failure and block allocation failure return `NULL` and must be handled by callers.

## Test/build signals
Tests can build repeated and divergent call paths and verify node reuse, parent linkage, `in_kernel`, and cleanup.

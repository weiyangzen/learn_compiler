# Research: sources/gcc/libiberty/fibheap.c

## Purpose
Implements a Fibonacci heap for priority-queue style workloads where cheap meld and decrease-key behavior matter.

## Important APIs/Data Structures
Public APIs include `fibheap_new`, `fibheap_insert`, `fibheap_min`, `fibheap_min_key`, `fibheap_union`, `fibheap_extract_min`, `fibheap_replace_data`, `fibheap_replace_key`, `fibheap_delete_node`, `fibheap_delete`, and `fibheap_empty`. The key structures are `struct fibheap` and `struct fibnode`, with circular doubly linked root/child lists, `parent`, `degree`, and `mark`.

## Control Flow
Insertion creates a singleton node and links it into the root list. `fibheap_extract_min` splices the minimum node's children into the root list, removes the minimum, and runs `fibheap_consolidate` to merge equal-degree trees; decrease-key paths use `fibheap_cut` and `fibheap_cascading_cut`, while deletion is implemented by forcing the key to `LONG_MIN` and extracting that node.

## Dependencies
Depends on `fibheap.h`, `libiberty.h`, and standard memory/string headers. Allocation uses `xcalloc`, and consolidation uses `memset` on a degree-indexed temporary array.

## Integration Points
This is a reusable container for compiler passes or graph algorithms that need opaque `void *` payloads keyed by `fibheapkey_t`.

## Risks
The implementation only supports decrease-key semantics cleanly; attempts to increase a key are rejected. Correctness depends on delicate pointer invariants in circular lists, and the consolidation scratch array is sized from `sizeof(long)`, so assumptions about maximum degree are embedded in the implementation.

## Test/Build Signals
There is no local unit test. Build and runtime confidence typically come from consumers that exercise insert/extract/decrease/delete behavior under load.

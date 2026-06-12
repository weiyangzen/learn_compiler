# Research: sources/linux/lib/min_heap.c

## Purpose
This file exports out-of-line wrappers for generic min-heap operations that are otherwise implemented as inline helpers in `linux/min_heap.h`.

## Important APIs/Data Structures
The exported APIs are `__min_heap_init`, `__min_heap_peek`, `__min_heap_full`, `__min_heap_sift_down`, `__min_heap_sift_up`, `__min_heapify_all`, `__min_heap_pop`, `__min_heap_pop_push`, `__min_heap_push`, and `__min_heap_del`. They operate on `min_heap_char` and use `struct min_heap_callbacks` for comparison and swap/copy behavior.

## Control Flow
Each function delegates directly to the matching `_inline` implementation. Mutating operations pass heap storage, element size, callbacks, and optional callback arguments through unchanged.

## Dependencies
It depends on `linux/export.h` and `linux/min_heap.h`. Correct behavior depends almost entirely on the inline implementation and callback contract.

## Integration Points
These symbols allow modules or non-inline call sites to use the generic min-heap implementation. Callers provide typed storage through the generic char heap representation and callbacks.

## Risks
Incorrect `elem_size` or callbacks can corrupt heap storage. Since these wrappers add no validation, all bounds and ordering assumptions are inherited from `linux/min_heap.h`.

## Test/Build Signals
No direct test is listed. Build success confirms wrapper/header compatibility; runtime testing should exercise push, pop, delete, full heap, and heapify cases with caller-specific callbacks.

# Research: sources/linux/include/linux/min_heap.h

## Purpose
This header provides a generic typed min-heap API for kernel code, with inline implementations and out-of-line function declarations. It supports caller-defined ordering and optional custom swapping.

## Important APIs/Data Structures
`MIN_HEAP_PREALLOCATED()` and `DEFINE_MIN_HEAP()` declare heap structs with `nr`, `size`, `data`, and optional preallocated storage. `struct min_heap_callbacks` supplies `less` and optional `swp`. Public macros include init, peek, full, sift up/down, heapify, pop, pop-push, push, and delete variants, each wrapping untyped `min_heap_char` internals.

## Control Flow
Push copies an element to the end and sifts up. Pop copies the last element to the root and sifts down. Delete swaps the indexed item with the last item, then sifts up and down. Heapify uses Floyd's bottom-up approach. Swap selection chooses 64-bit, 32-bit, byte, or custom swapping based on alignment and callback state.

## Dependencies
It includes bug, string, and types headers. It uses kernel macros such as `container_of`, `WARN_ONCE`, `__always_inline`, endian-neutral raw memory copying, and configuration checks for efficient unaligned access and 64-bit support.

## Integration Points
Users embed a generated heap type, initialize it with caller storage or preallocated storage, and provide comparison callbacks. The API is generic enough for schedulers, timers, resource queues, or any priority queue.

## Risks
Callbacks must impose a stable strict ordering suitable for heap operations. Empty pop and full push warn and fail. The macros rely on matching struct layout; manually calling `__min_heap_*` with wrong element sizes corrupts memory.

## Test/Build Signals
Build signals include type-correct macro expansion for each heap type. Runtime tests should cover push/pop ordering, delete by index, heapify from unsorted arrays, preallocated storage, custom swap callbacks, and boundary warnings.

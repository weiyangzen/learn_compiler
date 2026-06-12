# Research: sources/linux/lib/tests/min_heap_kunit.c

## Purpose
This file validates the generic min-heap API in both min-heap and max-heap configurations by swapping the comparison callback.

## Important APIs/Data Structures
- `struct min_heap_test_case` parameterizes whether the heap is min-oriented or max-oriented.
- `DEFINE_MIN_HEAP(int, min_heap_test)` creates the typed heap wrapper.
- `less_than()` and `greater_than()` implement ordering callbacks.
- `pop_verify_heap()` repeatedly pops and checks monotonic output ordering.

## Control Flow
Each KUnit case runs twice through `KUNIT_CASE_PARAM`: once as a min heap and once as a max heap. The heapify test builds a heap from fixed values and random values. The push test inserts fixed and random values. The pop-push test replaces initial sentinel values with fixed and random values. The delete test heapifies, removes random indexes, then verifies remaining pop order.

## Dependencies
The file depends on KUnit, `<linux/min_heap.h>`, module metadata, and `get_random_u32()`.

## Integration Points
The suite is named `min_heap` and directly exercises the inline min-heap API variants: `min_heap_init_inline`, `min_heapify_all_inline`, `min_heap_push_inline`, `min_heap_pop_inline`, `min_heap_pop_push_inline`, and `min_heap_del_inline`.

## Risks
Random value and delete-index generation can vary coverage across runs. The callbacks use integer ordering only, so the test does not cover custom swap functions or caller-provided callback arguments. Deleting random indexes checks heap invariants through final ordering, not internal tree shape.

## Test/Build Signals
Passing KUnit output for `test_heapify_all`, `test_heap_push`, `test_heap_pop_push`, and `test_heap_del` under both `min` and `max` parameters indicates the typed heap operations preserve expected order.

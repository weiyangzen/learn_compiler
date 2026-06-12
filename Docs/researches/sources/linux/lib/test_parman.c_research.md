# Research: sources/linux/lib/test_parman.c

## Purpose

`test_parman.c` stress-tests the priority array manager (`parman`) using the linear-sort algorithm. It randomly adds and removes many items assigned to random priorities, then verifies that the backing array remains sorted, compact according to resize-step rules, and internally indexed correctly.

## Important APIs and Data Structures

- `struct test_parman_prio` wraps `struct parman_prio` with a generated unique priority.
- `struct test_parman_item` wraps `struct parman_item`, tracks its priority, and records whether it is currently used.
- `struct test_parman` owns the `struct parman`, the simulated priority array, randomized priorities/items, PRNG state, budgets, and used-item count.
- `test_parman_lsort_ops` provides `parman_ops` with `resize`, `move`, `base_count`, `resize_step`, and `PARMAN_ALGO_TYPE_LSORT`.

## Control Flow

`test_parman_init()` calls `test_parman_lsort()`. The test creates a `test_parman`, initializes a backing array, creates the parman instance, seeds deterministic randomness, initializes priorities and items, and then runs operations until the fixed budget is exhausted. `test_parman_run()` toggles items between present and absent using `parman_item_add()` and `parman_item_remove()`, updating the simulated array at each returned index. After the run, `test_parman_check_array()` verifies sorted priority order, absence of forbidden gaps, correct item indices, matching used count, and acceptable trailing unused capacity. Cleanup removes live items, finalizes priorities, destroys parman, frees the array, and releases the wrapper.

## Dependencies

The module depends on kernel allocation, bit operations, deterministic pseudo-random state, and `<linux/parman.h>`.

## Integration Points

This file integrates with the parman callback contract: the tested subsystem calls `resize()` to adjust storage and `move()` to relocate ranges, while the test mirrors those changes in `prio_array`. It is a focused consumer of `parman_create()`, `parman_prio_init()`, `parman_item_add()`, `parman_item_remove()`, and related finalization APIs.

## Risks

The test is deterministic because of the fixed seed, which improves reproducibility but limits random coverage. Memory allocation failures surface as module-load failures. The simulated backing array must stay exactly aligned with parman callbacks; any manual change to array update logic can create false failures independent of parman behavior.

## Test and Build Signals

A successful run logs `Priority array check successful` and returns `0`. Any invariant violation logs a specific error and returns `-EINVAL`; allocation failures return `-ENOMEM`. Build success requires the parman API and algorithm enum used in the ops table.

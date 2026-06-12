# Research: sources/linux/mm/shuffle.h

## Purpose

`shuffle.h` is the internal interface for page allocator free-list randomization. It hides the implementation behind configuration and static-branch checks so callers can invoke shuffling hooks with minimal overhead when `CONFIG_SHUFFLE_PAGE_ALLOCATOR` is disabled or the `shuffle` parameter is off.

## Important APIs and Data Structures

The header defines `SHUFFLE_ORDER` as `MAX_PAGE_ORDER`, meaning shuffling applies at the allocator's maximum page order and above. With `CONFIG_SHUFFLE_PAGE_ALLOCATOR`, it declares `page_alloc_shuffle_key`, `__shuffle_free_memory(pg_data_t *pgdat)`, `__shuffle_zone(struct zone *z)`, and `shuffle_pick_tail()`.

Inline wrappers are `shuffle_free_memory()`, `shuffle_zone()`, and `is_shuffle_order()`. Without the configuration option, it provides stubs for `shuffle_pick_tail()`, `shuffle_free_memory()`, `shuffle_zone()`, and `is_shuffle_order()`.

## Control Flow

When enabled, `shuffle_free_memory()` and `shuffle_zone()` first test `page_alloc_shuffle_key` with `static_branch_unlikely()`. If the branch is false, they return immediately. If true, they call the implementation functions in `shuffle.c`. `is_shuffle_order()` also checks the static branch before returning whether an allocation/free order is at least `SHUFFLE_ORDER`.

When `CONFIG_SHUFFLE_PAGE_ALLOCATOR` is disabled, all wrappers are compile-time no-ops or constant false. This lets callers remain simple while avoiding runtime cost and unresolved symbols.

## Dependencies

The header depends on jump labels through `linux/jump_label.h` and on declarations for `pg_data_t`, `struct zone`, and memory-init annotations from the surrounding mm headers that include it. Its implementation partner is `sources/linux/mm/shuffle.c`.

## Integration Points

Buddy allocator and memory-initialization code include this header to randomize zones or whole nodes after free memory is available. Allocation/free-list paths can call `is_shuffle_order()` and `shuffle_pick_tail()` to decide whether to randomize list insertion behavior.

## Risks

The main risk is mismatched configuration assumptions. Callers must use the wrappers rather than calling `__shuffle_zone()` or `__shuffle_free_memory()` directly unless they already know the feature is enabled and desired. Because `SHUFFLE_ORDER` is tied to `MAX_PAGE_ORDER`, changes to allocator order definitions directly change shuffling scope. Static key use must remain consistent with `shuffle.c`; if the key is not enabled, calls silently do nothing.

## Test and Build Signals

Build signals are clean compilation with `CONFIG_SHUFFLE_PAGE_ALLOCATOR=y` and `n`, including callers that include the header in both cases. Runtime signals include no shuffling behavior before the static key is enabled, active shuffling after `shuffle=1`, and `is_shuffle_order()` returning true only for orders greater than or equal to `MAX_PAGE_ORDER` while the static key is active.

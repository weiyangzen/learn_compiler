# Research: sources/linux/mm/shuffle.c

## Purpose

`shuffle.c` implements page allocator free-list randomization for high-order free pages. When enabled by the `shuffle` kernel parameter and static branch, it shuffles free pages within zones to reduce the predictability of physical page allocation patterns.

## Important APIs and Data Structures

The file defines `DEFINE_STATIC_KEY_FALSE(page_alloc_shuffle_key)`, the runtime branch used by `shuffle.h`. The module parameter backing state is `static bool shuffle_param`, with custom `kernel_param_ops` that enables the static key when the parameter is set.

Externally used functions are `__shuffle_zone(struct zone *z)`, `__shuffle_free_memory(pg_data_t *pgdat)`, and `shuffle_pick_tail()`. `shuffle_valid_page()` is the local validator for candidate PFNs. The shuffle order is `SHUFFLE_ORDER`, defined in `shuffle.h` as `MAX_PAGE_ORDER`.

## Control Flow

Boot or memory initialization calls wrapper functions in `shuffle.h`, which check the static key before dispatching to this file. `shuffle_param_set()` parses the boolean kernel/module parameter and enables the static branch if true.

`__shuffle_zone()` locks the zone, aligns the starting PFN to the shuffle order, and walks order-sized PFN chunks across the zone. For each candidate PFN, it verifies that `page_i` is online, belongs to the same zone, is a buddy page, and has the expected order. It then chooses a random order-aligned PFN in the zone span, retrying up to `SHUFFLE_RETRY` times to find a distinct valid page. If both pages have the same pageblock migratetype, it swaps their `lru` list nodes with `list_swap()`. Periodically it drops the zone lock and reschedules to avoid excessive lock hold time.

`__shuffle_free_memory()` iterates every zone in a node and calls `shuffle_zone()`, which is the static-key wrapper. `shuffle_pick_tail()` supplies a cheap random bit stream used by allocator list insertion decisions: it refreshes a 64-bit random word when the cached bit count reaches zero and consumes one bit per call. It deliberately has no locking; races only perturb the random state.

## Dependencies

This file depends on memory zones, buddy allocator metadata, online PFN lookup, pageblock migratetypes, random number generation, module parameters, jump labels/static keys, and scheduler rescheduling. It includes local `internal.h` and `shuffle.h`.

## Integration Points

Allocator and memory initialization code include `shuffle.h` and call `shuffle_zone()` or `shuffle_free_memory()` when free memory should be randomized. Buddy allocator free-list placement can call `shuffle_pick_tail()` to randomly pick head or tail insertion when shuffling applies. `page_alloc_shuffle_key` is declared in `shuffle.h` and defined here.

## Risks

The shuffle must not move pages between incompatible free lists. `shuffle_valid_page()` and the migratetype check protect against swapping list nodes across order, zone, or migratetype boundaries. The random target is selected from `z->spanned_pages`, so holes and invalid PFNs are expected; retry exhaustion leaves a page unshuffled. Holding `zone->lock` while scanning can affect boot or hotplug latency, which is why the loop periodically drops the lock. This is not a cryptographically unbiased Fisher-Yates shuffle; modulo bias and PRNG bias are accepted by design.

## Test and Build Signals

Build coverage requires `CONFIG_SHUFFLE_PAGE_ALLOCATOR`. Boot-time testing should pass `shuffle=1` and verify that the static key is enabled. Runtime or debug testing should check for no allocator list corruption, no migratetype mismatches, valid behavior with sparse zones and memory holes, and reasonable boot/hotplug latency. With shuffling disabled, wrappers should compile away to no-ops and `shuffle_pick_tail()` should not influence allocation order.

# Research: sources/linux/include/linux/stackdepot.h

## Purpose
This header declares stack depot, a deduplicating storage service for stack traces used by debugging and sanitizing subsystems that need to keep many repeated traces compactly.

## Important APIs/Data Structures
Important types are `depot_stack_handle_t`, `depot_flags_t`, `union handle_parts`, and `struct stack_record`. APIs include `stack_depot_init()`, `stack_depot_request_early_init()`, `stack_depot_early_init()`, `stack_depot_save_flags()`, `stack_depot_save()`, `stack_depot_fetch()`, `stack_depot_print()`, `stack_depot_snprint()`, `stack_depot_put()`, `stack_depot_set_extra_bits()`, and `stack_depot_get_extra_bits()`.

## Control Flow
Users initialize stack depot either always, early during boot, or later with `stack_depot_init()`. Save calls hash and store stack frames, optionally allocating pool space and optionally taking a reference. Fetch/print helpers decode handles back to stored frames. `stack_depot_put()` releases references so records can be reclaimed.

## Dependencies
It depends on GFP allocation flags, page sizing, list and refcount concepts in the enabled implementation, and `CONFIG_STACKDEPOT` plus related max-frame configuration.

## Integration Points
KASAN, memory debugging, allocation tracking, and other diagnostics use stack depot handles instead of storing repeated raw frame arrays per object.

## Risks
Risks include calling save/fetch before initialization, allowing allocation in contexts that cannot allocate, forgetting `stack_depot_put()` for handles saved with `STACK_DEPOT_FLAG_GET`, overflowing or misusing extra handle bits, and depending on internals of `struct stack_record`.

## Test/Build Signals
Signals include builds with and without `CONFIG_STACKDEPOT`, early and late initialization paths, KASAN or allocation-tracking tests, save/fetch deduplication checks, no-allocation context tests, and refcount/reclaim coverage.

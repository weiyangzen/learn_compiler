# Research: sources/linux/include/kunit/skbuff.h

## Purpose
This header adds KUnit resource-management helpers for networking `struct sk_buff` allocations so tests can allocate skb objects and rely on automatic cleanup.

## Important APIs/Data Structures
`kunit_zalloc_skb()` allocates an skb with `alloc_skb()`, pads/zeros the requested length through `skb_pad()`, and registers `kunit_action_kfree_skb()` as a deferred action. `kunit_kfree_skb()` releases the registered action early.

## Control Flow
Allocation first obtains the skb, then initializes the requested data area. If either allocation or padding fails, it returns `NULL`. After successful initialization, `kunit_add_action_or_reset()` registers cleanup; if registration fails, the action is immediately reset, so the skb is freed and `NULL` is returned. Manual free uses `kunit_release_action()`, which executes the cleanup and removes the deferred action.

## Dependencies
The header depends on `kunit/resource.h` and `linux/skbuff.h`.

## Integration Points
Networking KUnit tests can use this instead of raw `alloc_skb()` when the skb lifetime is tied to a `struct kunit`.

## Risks
Callers must not double-free an skb after `kunit_kfree_skb()`. The helper only covers skbs registered through the matching action/context pair. `skb_pad()` failure causes cleanup through skb internals and returns `NULL`.

## Test/Build Signals
Build signals require networking skb APIs and KUnit resources. Runtime tests should cover automatic cleanup, early release, `NULL` skb handling, and allocation-failure paths.

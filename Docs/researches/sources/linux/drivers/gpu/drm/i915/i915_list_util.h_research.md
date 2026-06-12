# Research: sources/linux/drivers/gpu/drm/i915/i915_list_util.h

## Purpose
This header provides small list manipulation helpers used by i915 code that needs controlled pointer updates, including RCU-aware checks.

## Important APIs and Data Structures
`__list_del_many(struct list_head *head, struct list_head *first)` reconnects `first` to `head` and publishes `head->next` with `WRITE_ONCE()`. `list_is_last_rcu()` checks whether a node's `next` pointer reaches the list head using `READ_ONCE()`.

## Control Flow
Both helpers are inline and perform direct pointer operations. There is no allocation or iteration.

## Dependencies
It depends on Linux list primitives and `READ_ONCE`/`WRITE_ONCE` from `<asm/rwonce.h>`.

## Integration Points
The helpers are intended for i915 list users that need batch deletion or lockless/RCU-friendly last-element checks while preserving compiler-visible ordering of pointer loads/stores.

## Risks
`__list_del_many()` is low-level and assumes the caller has already validated list topology and locking. Misuse can corrupt list links. `list_is_last_rcu()` is only a read-side primitive and does not by itself provide lifetime safety.

## Test/Build Signals
Build is header-only. Correctness should be covered indirectly by list users, especially under lockdep, KASAN, and RCU debug configurations.

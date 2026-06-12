# Research: sources/linux/arch/x86/kernel/cpu/mce/genpool.c

## Purpose
This file provides a lockless, fixed-size event pool for MCE records that can be used safely from machine-check context. It decouples error capture from later printing and decoding by storing `mce_hw_err` records in a genalloc pool plus llist.

## Important APIs/data structures
- `mce_gen_pool_init()`: one-time allocator initialization.
- `mce_gen_pool_add(struct mce_hw_err *err)`: allocates a node, copies the record, and appends it to the lockless list.
- `mce_gen_pool_process()`: drains the list in workqueue context and dispatches records to the decoder chain.
- `mce_gen_pool_prepare_records()`: drains and reverses the list for panic printing while dropping duplicates.
- `struct mce_evt_llist`: embeds an `llist_node` plus `mce_hw_err`.

## Control flow
`mce_gen_pool_init()` lazily creates a `gen_pool` sized to at least `MCE_MIN_ENTRIES` and scaled by CPU count. `mce_gen_pool_add()` first applies `filter_mce()`, then allocates a node from the pool, copies the error, and appends it to `mce_event_llist`; if the pool is full, it emits a rate-limited warning and drops the record.

Normal deferred handling uses `mce_gen_pool_process()`, which removes all pending nodes, reverses them to restore chronological order, invokes `blocking_notifier_call_chain()` for each `struct mce`, and frees the node back to the pool. Panic handling uses `mce_gen_pool_prepare_records()` instead; it removes all nodes, reverses while deduplicating equivalent records from shared banks, and returns the new list head to the panic path.

## Dependencies
- `genalloc`, `llist`, and kernel memory allocation.
- Shared MCE helpers `filter_mce()`, `mce_cmp()`, and the decoder notifier chain.

## Integration points
- Called by `core.c` from both polling/exception logging paths and panic handling.
- Serves as the queue between MCE-context capture and workqueue-context decoder processing.

## Risks
- The pool is fixed-size by design; sustained storms can exhaust it and drop records.
- Duplicate suppression is only used during panic processing, not normal logging, so behavior differs between fatal and nonfatal paths.
- Because it is intended for MCE context, any future change that adds blocking or non-lockless behavior would be dangerous.

## Test/build signals
- Build signals: always part of the core MCE object set.
- Runtime signals: `MCE records pool full!` warnings indicate underprovisioning or storms; successful deferred printing/log consumption validates the queueing path.

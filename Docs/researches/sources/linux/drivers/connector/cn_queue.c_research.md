# Research: sources/linux/drivers/connector/cn_queue.c

## Purpose
This file implements the connector callback registry and its lifetime management. It owns the list of registered connector callbacks, enforces unique callback IDs, and provides the allocation/freeing path for the connector queue device.

## Important APIs/data structures
- `struct cn_queue_dev` is managed here as the owner of `queue_list`, `queue_lock`, `refcnt`, and the netlink socket pointer.
- `struct cn_callback_entry` instances are allocated by `cn_queue_alloc_callback_entry()` and released by `cn_queue_release_callback()`.
- `cn_cb_equal()` compares `struct cb_id` values.
- Public helpers: `cn_queue_add_callback()`, `cn_queue_del_callback()`, `cn_queue_alloc_dev()`, `cn_queue_free_dev()`.

## Control flow
`cn_queue_alloc_dev()` creates the queue device and initializes its list, lock, and reference count. `cn_queue_add_callback()` allocates a callback entry, scans the list under `queue_lock` to reject duplicates, inserts the new entry if unique, and initializes its sequence/group metadata. `cn_queue_del_callback()` removes a matching entry from the list and drops its reference. `cn_queue_free_dev()` unlinks all entries, then waits in a loop until the queue device refcount reaches zero before freeing the device itself.

## Dependencies
- Depends on connector-core structures declared in `<linux/connector.h>`.
- Uses kernel list management, refcounting, atomic counters, spinlocks, and sleep/delay helpers.
- Cooperates closely with `connector.c`, which increments entry references while dispatching callbacks.

## Integration points
- Serves as the storage and synchronization backend for the connector core’s callback lookup and send logic.
- Callback groups default to `cbq->id.id.idx`, which matches connector netlink group routing in `connector.c`.

## Risks
- `cn_queue_free_dev()` waits in one-second sleep intervals for outstanding references; a leaked callback reference elsewhere can stall module teardown indefinitely.
- The duplicate-ID rejection policy is strict and global for a queue device, so independent subsystems cannot share a `cb_id`.
- Reference-count correctness is distributed across this file and `connector.c`; any missed `refcount_inc`/release pair creates either use-after-free or teardown hangs.

## Test/build signals
- Build signal: this file is part of the `cn.o` composite object.
- Runtime positive signal: callbacks can be added and deleted without duplicate-ID conflicts.
- Runtime failure signals: duplicate registration returns `-EINVAL`, allocation failures return `-ENOMEM`, and teardown logs repeated “Waiting for ... to become free” messages if references are stuck.

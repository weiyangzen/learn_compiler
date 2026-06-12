# Research: sources/linux/drivers/md/dm-vdo/thread-registry.c

## Purpose
`thread-registry.c` implements a generic current-thread registry that maps `task_struct *current` to an arbitrary pointer. It allows VDO subsystems to recover per-thread context without explicit parameters.

## Important APIs/Data Structures
The exported functions are `vdo_initialize_thread_registry()`, `vdo_register_thread()`, `vdo_unregister_thread()`, and `vdo_lookup_thread()`. The backing structures are `struct thread_registry`, containing an RCU-protected list plus spinlock, and `struct registered_thread`, containing list links, the stored pointer, and the registered task.

## Control Flow
Initialization sets up the list head and spinlock. Registration initializes the new node, records `current`, takes the lock, removes any existing entry for the same task, appends the new node with `list_add_tail_rcu()`, and asserts that duplicate registration did not occur. Unregistration finds and removes the current task's node under the lock, asserts it existed, then calls `synchronize_rcu()` before reinitializing links. Lookup runs under `rcu_read_lock()`, scans the list with `list_for_each_entry_rcu()`, and returns the pointer for `current` if present.

## Dependencies
The file uses `<asm/current.h>`, Linux RCU list helpers, spinlocks from the header, and `permassert.h` for log-only assertions. It intentionally avoids logging while holding the registry lock.

## Integration Points
`thread-device.c` wraps this registry for device ids. Other VDO facilities can create their own `thread_registry` instances for allocator, memory-accounting, or diagnostic context.

## Risks
The caller owns `struct registered_thread` storage and the pointed-to context, so both must remain valid until after unregister completes. Duplicate registration is treated as an assertion violation but the implementation still replaces the old entry and waits for RCU readers. Forgetting to unregister leaves stale task/context associations. Lookup only matches the current task, not arbitrary tasks.

## Test/Build Signals
Tests should cover initialize/register/lookup/unregister, duplicate registration behavior, lookup from an unregistered thread, and concurrent lookup while unregister waits for RCU. Lockdep/RCU debug builds are useful signals for misuse.

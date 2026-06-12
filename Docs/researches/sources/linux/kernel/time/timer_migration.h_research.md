# Research: sources/linux/kernel/time/timer_migration.h

## Purpose

`timer_migration.h` defines the shared data structures and public entry points for timer migration. It is the contract between the core timer code and `timer_migration.c`, while also providing no-op stubs when timer migration is unavailable.

## Important APIs/Data Structures

- `TMIGR_CHILDREN_PER_GROUP` is the fixed group fanout. It is set to 8 and must remain a power of two.
- `struct tmigr_event` represents the next migratable timer event for a CPU or child group. It contains a `timerqueue_node`, the target `cpu`, and an `ignore` hint used when the owner is active.
- `struct tmigr_group` describes an internal hierarchy node with a raw spinlock, parent pointer, parent-visible `groupevt`, reliable `next_expiry`, child event queue, atomic migration state, setup topology fields, parent `groupmask`, and setup list node.
- `struct tmigr_cpu` describes per-CPU participation: lock, `available`, `idle`, `remote`, parent group pointer, group mask, cached `wakeup`, and the CPU's own event.
- `union tmigr_state` packs the group's active-child mask, migrator child mask, and sequence counter into a single `u32` for atomic read/compare-exchange updates.
- Real APIs under `CONFIG_SMP && CONFIG_NO_HZ_COMMON`: `tmigr_handle_remote()`, `tmigr_requires_handle_remote()`, `tmigr_cpu_activate()`, `tmigr_cpu_deactivate()`, `tmigr_cpu_new_timer()`, and `tmigr_quick_check()`.
- Stub APIs without timer migration: empty remote/activate handlers and `tmigr_requires_handle_remote()` returning false.

## Control Flow

The header itself has no runtime control flow. It shapes the implementation by making `tmigr_event` embeddable in both CPU and group objects, and by making `union tmigr_state` atomically comparable as one word.

At compile time, timer code sees real declarations only for SMP kernels with common NO_HZ support. Otherwise callers can still invoke the harmless subset of functions that are stubbed here, and code paths that need return values from deactivation/new-timer/quick-check are expected to be compiled only when the real implementation exists.

## Dependencies

- Requires the surrounding kernel headers to provide `struct timerqueue_node`, `struct timerqueue_head`, `raw_spinlock_t`, `atomic_t`, `u64`, `u8`, `bool`, and `struct list_head`.
- Depends semantically on `timer_migration.c` for lock ordering, lifetime, group setup, state transition, and timerqueue maintenance rules.
- Depends on `CONFIG_SMP` and `CONFIG_NO_HZ_COMMON` to expose the real migration interface.

## Integration Points

- Included by `timer_migration.c` for concrete structure definitions.
- Included by timer/tick code that activates CPUs, deactivates CPUs, checks remote work, queues new idle timers, or quickly forecasts next migration events.
- The `tmigr_event.nextevt` member integrates directly with kernel `timerqueue`.
- `tmigr_cpu.wakeup` is the handoff back to idle/tick code when the migration hierarchy is fully idle.

## Risks

- Changing layout or semantics of `union tmigr_state` can break atomic updates and endianness-independent field handling.
- `TMIGR_CHILDREN_PER_GROUP` drives bitmask size assumptions in the implementation; values above the 8-bit active/migrator masks would be invalid.
- The parent pointer comment permits some lockless reads with conservative outcomes, but repeated parent access in one action requires locking or a stable local copy.
- `ignore` is a hint but is also used to avoid queue removal on active paths; misuse can create excess remote expiry or missed queue cleanup.
- Stub coverage is intentionally partial. Adding unconditional callers for `tmigr_cpu_deactivate()`, `tmigr_cpu_new_timer()`, or `tmigr_quick_check()` in unsupported configs would need matching stubs.

## Test/Build Signals

- Compile coverage should include both `CONFIG_SMP && CONFIG_NO_HZ_COMMON` and stub configurations.
- The implementation validates the fanout with a build-time power-of-two check.
- Structure changes should be tested with timer migration boot, CPU idle transitions, CPU hotplug, and NO_HZ idle paths because this header defines shared state touched by all of them.

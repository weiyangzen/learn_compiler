# Research: sources/linux/kernel/rcu/sync.c

## Purpose

`sync.c` implements `struct rcu_sync`, a small RCU-assisted synchronization helper for lightweight reader-writer locking patterns. Updaters call `rcu_sync_enter()` to force later readers away from a fast path, perform work while readers use a slow path, and call `rcu_sync_exit()` to eventually allow readers back onto the fast path after an RCU grace period.

The file exists to avoid unnecessary grace-period waits when enter/exit pairs are closely spaced. It does this with a compact state machine and one embedded `rcu_head` callback.

## Important APIs/Data Structures

- `struct rcu_sync` is defined in `<linux/rcu_sync.h>` and is used here through:
  - `gp_wait`, whose waitqueue lock is aliased as `rss_lock`.
  - `gp_state`, the state-machine value.
  - `gp_count`, the nesting/count of active updater sections.
  - `cb_head`, the embedded RCU callback head.
- State values:
  - `GP_IDLE`: readers may use the fast path.
  - `GP_ENTER`: an enter transition has started and is waiting for a grace period.
  - `GP_PASSED`: at least one grace period has passed after fast-path disabling.
  - `GP_EXIT`: an exit callback has been queued to re-enable fast paths after a grace period.
  - `GP_REPLAY`: a new enter/exit cycle happened while the exit callback was still pending, so the callback must be queued again.
- Public functions:
  - `rcu_sync_init()` zeroes the structure and initializes the waitqueue.
  - `rcu_sync_enter()` disables reader fast paths and waits until the disabling grace period has passed.
  - `rcu_sync_exit()` drops one updater reference and queues or replays the exit grace-period callback when the last updater leaves.
  - `rcu_sync_dtor()` waits for pending callbacks to settle before object destruction.
- Internal functions:
  - `rcu_sync_call()` queues `rcu_sync_func()` with `call_rcu_hurry()`.
  - `rcu_sync_func()` is the shared callback for both enter-side and exit-side transitions.

## Control Flow

`rcu_sync_init()` prepares a zeroed object in `GP_IDLE`.

`rcu_sync_enter()` acquires `rss_lock`. If the object is idle, it switches to `GP_ENTER`, increments `gp_count`, drops the lock, waits for a full RCU grace period with `synchronize_rcu()`, and then directly invokes `rcu_sync_func()` on the embedded callback head. That direct invocation completes the equivalent of an enter-side callback without requiring callback infrastructure during early boot and can benefit from expedited/blocking grace-period paths. If another updater has already started the transition, the caller only increments `gp_count` and waits until `gp_state >= GP_PASSED`.

`rcu_sync_func()` runs under `rss_lock`. If `gp_count` is nonzero, the callback represents the grace period after reader fast paths were disabled, so it moves to `GP_PASSED` and wakes waiters. If no updater is active and state is `GP_REPLAY`, it converts the replay request back to `GP_EXIT` and queues itself again. Otherwise no updater remains and the exit grace period has elapsed, so it returns to `GP_IDLE`.

`rcu_sync_exit()` decrements `gp_count`. The last exiting updater queues `rcu_sync_func()` when state is `GP_PASSED`, moving to `GP_EXIT`. If the last exit occurs while an exit callback is already pending, it marks `GP_REPLAY` so the callback will requeue itself and wait for another grace period before readers are released.

`rcu_sync_dtor()` asserts that no active updater remains, normalizes `GP_REPLAY` to `GP_EXIT`, and calls `rcu_barrier()` if a callback may still be pending. After the barrier, state should be back to `GP_IDLE`.

## Dependencies

- `<linux/rcu_sync.h>` provides the `struct rcu_sync` declaration and reader-facing helpers such as `rcu_sync_is_idle()`.
- `<linux/sched.h>` and waitqueue infrastructure provide wait/wake behavior.
- RCU APIs used here are `synchronize_rcu()`, `call_rcu_hurry()`, and `rcu_barrier()`.
- The implementation uses spinlock/waitqueue locking through `gp_wait.lock`, `READ_ONCE()`, `WRITE_ONCE()`, and `WARN_ON_ONCE()` state checks.

## Integration Points

- Reader-side code elsewhere queries the `rcu_sync` state to choose a fast or slow path.
- Updater-side code wraps update windows with `rcu_sync_enter()` and `rcu_sync_exit()`.
- `call_rcu_hurry()` integrates with the broader RCU callback subsystem and requests prompt callback handling for exit transitions.
- `rcu_sync_dtor()` is required before freeing an object that might have an in-flight embedded callback.

## Risks

- `gp_count` must be balanced. An unmatched enter or exit leaves readers permanently slow-pathing or triggers warnings.
- State transitions rely on holding `rss_lock`; accessing or mutating `gp_state` outside the expected lock/atomic protocol can race readers and callbacks.
- The embedded callback head means callers must not free the containing object until `rcu_sync_dtor()` has observed callback quiescence.
- Closely spaced enter/exit cycles depend on the `GP_REPLAY` path. Bugs there can prematurely return to `GP_IDLE`, allowing readers back to the fast path before an update is fully ordered.
- `rcu_sync_enter()` can sleep while waiting for a grace period, so it is not suitable for atomic contexts.

## Test/Build Signals

- `WARN_ON_ONCE()` checks catch impossible states such as callback execution in `GP_IDLE`/`GP_PASSED`, exit from `GP_IDLE`, destructor with active count, and destructor before state settles.
- Functional tests should exercise isolated enter/exit, nested or concurrent enter calls, rapid enter/exit replay, and destruction with a pending callback.
- Build validation mainly depends on `CONFIG_RCU` infrastructure and the public `rcu_sync` header matching this state-machine implementation.

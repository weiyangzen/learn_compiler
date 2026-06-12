# Research: sources/linux/kernel/power/autosleep.c

## Purpose
`autosleep.c` implements opportunistic system sleep: when enabled, it repeatedly tries to enter suspend or hibernation once wakeup-source accounting indicates no active wakeups.

## Important APIs/Data Structures
- `autosleep_state` stores the target suspend state or hibernation sentinel.
- `autosleep_wq` is an ordered workqueue used to serialize autosleep attempts.
- `autosleep_lock` protects state transitions and coordinates with suspend entry.
- `autosleep_ws` is a wakeup source used while changing autosleep state.
- Public functions include `queue_up_suspend_work()`, `pm_autosleep_state()`, `pm_autosleep_lock()`, `pm_autosleep_unlock()`, `pm_autosleep_set_state()`, and `pm_autosleep_init()`.

## Control Flow
`pm_autosleep_init()` registers the `autosleep` wakeup source and creates an ordered workqueue. `pm_autosleep_set_state()` temporarily holds the wakeup source, updates the target state under `autosleep_lock`, enables/disables autosleep wakeup-source behavior, and queues work for active sleep states. `try_to_suspend()` reads and saves wakeup counts, aborts if system state changed or the target is `PM_SUSPEND_ON`, enters hibernation for states beyond suspend states or `pm_suspend()` otherwise, then compares final wakeup counts. If the system woke without a visible new wakeup event, it waits half a second to avoid a tight suspend/wake loop, and finally requeues itself while autosleep remains enabled.

## Dependencies
- Power core helpers from `power.h`, including wakeup count, wakeup source, suspend, hibernate, and autosleep wakeup-source controls.
- Workqueue and mutex infrastructure.
- `CONFIG_HIBERNATION` gates acceptance of hibernation-like states.

## Integration Points
- `/sys/power` state handling can call `pm_autosleep_set_state()` to enable opportunistic sleep.
- Wakeup source accounting determines whether autosleep can enter a sleep state.
- Other PM code can use `pm_autosleep_lock()`/`unlock()` to coordinate operations that must not race autosleep attempts.

## Risks
- The file documents a deadlock hazard: directly taking `autosleep_lock` is only safe while a wakeup source is active, otherwise `try_to_suspend()` may freeze the caller.
- Requeueing is unconditional at the end of `try_to_suspend()` but `queue_up_suspend_work()` only queues for active states.
- If wakeup counts do not advance for unknown wakeups, the delay mitigates but does not diagnose repeated wake loops.

## Test/Build Signals
- Build should cover hibernation enabled and disabled cases.
- Runtime tests should set autosleep off/on, suspend states, and hibernation states, then verify wakeup-source accounting prevents sleep while active.
- Workqueue behavior should show ordered, non-overlapping suspend attempts and no requeue once state returns to `PM_SUSPEND_ON`.

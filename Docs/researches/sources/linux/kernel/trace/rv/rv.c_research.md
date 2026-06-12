# Research: sources/linux/kernel/trace/rv/rv.c

## Purpose
Implements the core Runtime Verification tracefs interface, monitor registry, global monitoring switch, monitor enable/disable paths, and per-task monitor slot accounting.

## Important APIs/Data Structures
- `rv_register_monitor()` and `rv_unregister_monitor()` manage monitor lifetime, tracefs directories, and list ordering.
- `rv_enable_monitor()` and `rv_disable_monitor()` enable single monitors or immediate child monitors of a container.
- `rv_get_task_monitor_slot()` and `rv_put_task_monitor_slot()` allocate bounded per-task monitor slots.
- `rv_monitoring_on()` exposes the global monitoring gate used by monitor runtimes.
- Tracefs files include `available_monitors`, `enabled_monitors`, `monitoring_on`, and per-monitor `enable` and `desc` files.

## Control Flow
- Initialization creates the `rv` root, `monitors` directory, monitor list files, global switch, reactor files, then turns monitoring on.
- Registration validates unique names, rejects nesting deeper than one level, creates a monitor directory, populates reactor controls, and keeps children adjacent to parents.
- Enabling a container walks immediate children and rolls back if any child fails; disabling a container disables children and synchronizes tracepoint unregistration once.
- Writing `enabled_monitors` enables a monitor by name, disables with a leading `!`, and strips a `parent:child` prefix if present.
- Turning monitoring on resets enabled monitors before accepting new events so skipped events do not leave automata stale.

## Dependencies
- Uses tracefs, seq_file, mutex guards, task slot limits from `CONFIG_RV_PER_TASK_MONITORS`, tracepoint synchronization, and optional RV trace events.
- Calls into `rv_reactors.c` through `init_rv_reactors()` and `reactor_populate_monitor()`.

## Integration Points
- All monitor modules register through this file, and userspace controls monitors through the tracefs files it creates.
- Monitor runtimes rely on the global `monitoring_on` state and on tracepoint synchronization when disabling or re-enabling monitors.

## Risks
- Container detection depends on child ordering and absent enable callbacks, so registration order matters.
- Per-task slot exhaustion returns `-EBUSY`, which can prevent simultaneous monitor activation.
- Tracepoint synchronization is essential before freeing or reinitializing monitor state.

## Test/Build Signals
- Build signal is successful RV core compilation with `CONFIG_RV_MON_EVENTS` combinations.
- Runtime signals are correct contents of tracefs lists, successful echo-based enable/disable, reset on monitoring re-enable, and clean module unregister behavior.

# Research: sources/linux/kernel/trace/rv/monitors/deadline/deadline.c

## Purpose
`deadline.c` registers the top-level Runtime Verification monitor container for deadline scheduler specifications. It does not implement a concrete automaton itself; instead it exposes a named RV monitor named `deadline` and prepares shared scheduler-class state for other deadline-related monitors.

## Important APIs/Data Structures
- `struct rv_monitor rv_deadline` describes the monitor name, description, callbacks, and enabled state.
- `rv_ext_sched_class` is a global `struct sched_class *` used by other monitors to reference the `ext_sched_class` when `CONFIG_SCHED_CLASS_EXT` is enabled.
- `register_deadline()` resolves optional scheduler class state and calls `rv_register_monitor()`.
- `unregister_deadline()` unregisters the monitor through `rv_unregister_monitor()`.
- Module metadata identifies the license, author, and description.

## Control Flow
On module initialization, `register_deadline()` checks whether `CONFIG_SCHED_CLASS_EXT` is enabled. If so, it looks up the non-exported `ext_sched_class` symbol with `kallsyms_lookup_name()` and stores it in `rv_ext_sched_class`, warning if unavailable. It then registers `rv_deadline` with the RV core.

On module exit, `unregister_deadline()` removes `rv_deadline` from the RV core. The monitor callbacks are `NULL`, so this container has no direct enable, disable, or reset behavior.

## Dependencies
- RV core APIs and `struct rv_monitor` from `linux/rv.h`.
- Scheduler class type definitions from kernel scheduler headers indirectly available to this file and `deadline.h`.
- `kallsyms_lookup_name()` when extended scheduler class support is configured.
- Local `"deadline.h"` for shared declarations used by other deadline monitor files.
- Module and init infrastructure.

## Integration Points
- Registered as the `deadline` monitor visible to RV users.
- Provides a container for several deadline scheduler specifications referenced by Kconfig help.
- Shares `rv_ext_sched_class` with other monitor implementations that need to compare against the extended scheduler class.
- Built when `CONFIG_RV_MON_DEADLINE` is selected by the RV Makefile.

## Risks
- `kallsyms_lookup_name("ext_sched_class")` can fail, leaving `rv_ext_sched_class` null and causing dependent monitors to degrade or fail.
- The container has no enable/disable callbacks, so concrete behavior must come from companion monitors; enabling only this object may not enforce a specification by itself.
- Reliance on a string symbol lookup is sensitive to scheduler symbol naming and kallsyms availability.

## Test/Build Signals
- Enabling `CONFIG_RV_MON_DEADLINE` should build this module/object with the RV subsystem.
- Loading or initializing the monitor should call `rv_register_monitor()` successfully.
- With `CONFIG_SCHED_CLASS_EXT=y`, absence of `ext_sched_class` should produce the warning `rv: Missing ext_sched_class, monitors may not work.`
- Unload should unregister the `deadline` monitor cleanly.

# Research: sources/linux/lib/notifier-error-inject.h

## Purpose
`notifier-error-inject.h` defines the small shared contract between the generic notifier error-injection helper and subsystem-specific injector modules.

## Important APIs/Data Structures
- `struct notifier_err_inject_action` stores an event value, an errno, and a debugfs-visible name.
- `NOTIFIER_ERR_INJECT_ACTION(action)` initializes `.name` and `.val` from an event constant.
- `struct notifier_err_inject` embeds the `struct notifier_block` plus a flexible action array that must be sentinel-terminated.
- `notifier_err_inject_dir` and `notifier_err_inject_init()` are declared for adapter modules.

## Control Flow
The header has no executable flow. Callers define a static `struct notifier_err_inject` with action entries, call `notifier_err_inject_init()`, and then register `err_inject.nb` on a notifier chain.

## Dependencies
It includes atomic, debugfs, and notifier headers because users need `struct dentry`, notifier block types, and event registration helpers.

## Integration Points
Subsystem modules such as PM and OF reconfiguration include this header to share debugfs action setup and callback behavior without duplicating the generic error-injection logic.

## Risks
The flexible array contract relies on the caller adding `{}` as the final action. Missing the sentinel can make the helper walk past the array. The macro only fills two fields, so the caller must allow the error field to default to zero.

## Test/Build Signals
Build checks should include at least one adapter module using the macro and helper declaration. Runtime checks are provided indirectly by successful debugfs creation and notifier registration in the adapter modules.


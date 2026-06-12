# Research: sources/linux/lib/notifier-error-inject.c

## Purpose
`notifier-error-inject.c` implements the shared debugfs support used by notifier error-injection modules to force selected notifier events to return configured errors.

## Important APIs/Data Structures
- `struct notifier_err_inject` embeds a notifier block and a sentinel-terminated action array.
- `struct notifier_err_inject_action` maps an event value to a name and mutable error code.
- `notifier_err_inject_dir` is the exported top-level debugfs directory.
- `notifier_err_inject_init()` initializes the notifier block and creates per-action debugfs files.

## Control Flow
Module init creates `/sys/kernel/debug/notifier-error-inject`. Subsystem-specific modules call `notifier_err_inject_init()`, which sets the callback and priority, creates an `actions` subdirectory, and exposes each action's `error` file. The callback scans actions for the event value, logs when a nonzero error is injected, and returns `notifier_from_errno(err)`.

## Dependencies
The file depends on debugfs, module infrastructure, notifier return-code conversion, and the local header `notifier-error-inject.h`.

## Integration Points
PM, OF reconfiguration, and similar adapter modules share this helper and register the returned notifier block with their subsystem notifier chains.

## Risks
Debugfs file creation errors are not deeply checked, so partial trees may exist if debugfs operations fail. Configured errors are clamped to `[-MAX_ERRNO, 0]`, which prevents positive returns but can surprise tests expecting arbitrary values. Action arrays must end with a zero sentinel.

## Test/Build Signals
Build coverage should confirm the exported helper and directory symbol. Runtime validation includes debugfs directory creation, writable `error` files, notifier callback logs, and subsystem notifier calls receiving the injected errno.


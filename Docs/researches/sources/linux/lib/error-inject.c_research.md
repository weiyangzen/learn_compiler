# Research: sources/linux/lib/error-inject.c

## Purpose

`error-inject.c` builds and exposes the whitelist of functions that are safe targets for function-level error injection.

## Important APIs and Data Structures

- `struct ei_entry` records a whitelisted function address range, error type, and owning module pointer.
- `error_injection_list` is the global protected list of entries.
- `within_error_injection_list()` tests whether an address is injectable.
- `get_injectable_error_type()` returns the configured injection type for an address.
- `populate_error_injection_list()` translates linker or module whitelist entries into runtime list entries.

## Control Flow

Late initialization populates entries from the built-in `_error_inject_whitelist` section. For each source entry, the code dereferences any symbol descriptor, validates that the address is kernel text, looks up symbol size and offset, allocates an `ei_entry`, and appends it under `ei_mutex`. With module support, a notifier adds entries for modules entering `MODULE_STATE_COMING` and removes entries owned by modules entering `MODULE_STATE_GOING`. A debugfs file under `error_injection/list` renders each whitelisted symbol and its error type through seq operations.

## Dependencies

The file depends on `linux/error-injection.h`, kallsyms size lookup, kprobes text-address validation, module notifiers, debugfs, seq files, slab allocation, linker section symbols, mutexes, and list helpers.

## Integration Points

BPF or other function-level error injection users query this whitelist before overriding return values. Modules participate by carrying `ei_funcs` metadata. Debugfs gives operators and tests a visible list of injectable functions.

## Risks

Failed symbol lookup or allocation silently leaves some entries absent after logging. The whitelist uses function address ranges, so incorrect symbol sizes would affect authorization. Module unload cleanup depends on the stored module pointer. Debugfs setup errors only affect observability, not whitelist population.

## Test and Build Signals

Signals include built-in whitelist entries appearing in debugfs, module entries appearing and disappearing across load/unload, invalid entries logging lookup failures, `within_error_injection_list()` matching interior addresses but not boundaries, and `get_injectable_error_type()` returning `-EINVAL` for non-whitelisted addresses.

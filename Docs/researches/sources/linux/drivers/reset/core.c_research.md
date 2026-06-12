# Research: sources/linux/drivers/reset/core.c

## Purpose
This file implements the generic Linux reset-controller framework. It lets reset providers register `reset_controller_dev` instances and lets consumers acquire, assert, deassert, pulse, rearm, release, count, and bulk-manage reset controls via firmware references.

## Important APIs/data structures
Core private structures are `struct reset_control`, `struct reset_control_array`, and `struct reset_gpio_lookup`. Exported APIs include `reset_controller_register()`, `devm_reset_controller_register()`, `reset_control_reset()`, `reset_control_assert()`, `reset_control_deassert()`, `reset_control_status()`, `reset_control_acquire()`, `reset_control_release()`, bulk variants, `__reset_control_get()`, `__devm_reset_control_get()`, `__device_reset()`, `fwnode_reset_control_array_get()`, `devm_reset_control_array_get()`, and `reset_control_get_count()`.

## Control flow
Providers register into a global list protected by `reset_list_mutex`. Consumers parse `resets` or optional `reset-gpios` firmware references, find a matching controller, translate the firmware specifier, and allocate or reuse a `reset_control`. Operation calls dereference the provider through SRCU, apply shared/exclusive semantics, and call provider ops. Bulk and array helpers sequence multiple reset controls with rollback on failure.

## Dependencies
The framework depends on device core, fwnode/OF/ACPI helpers, module ownership, mutexes, krefs, IDA, SRCU, GPIO lookup helpers, and auxiliary bus support for the reset-gpio fallback path.

## Integration points
Provider drivers in this directory call `reset_controller_register()` or its devm variant. Consumer drivers use public reset APIs declared in kernel reset headers. The GPIO fallback creates auxiliary `reset.gpio` devices when a consumer uses `reset-gpios`.

## Risks
Shared reset semantics are subtle: mixing pulse reset with assert/deassert on the same shared handle is guarded by warnings and errors. Provider unregister intentionally numbs outstanding handles, so consumers can see `-ENODEV`. GPIO fallback currently supports only two-cell GPIO specifiers. Firmware translation errors propagate as probe deferrals or `-EINVAL`.

## Test/build signals
The file is always built as `core.o` by the reset Makefile. Build health is critical for all reset providers and consumers. Runtime signals include successful provider registration, correct firmware reset count parsing, and expected behavior of optional resets returning `NULL` or zero-success operations.

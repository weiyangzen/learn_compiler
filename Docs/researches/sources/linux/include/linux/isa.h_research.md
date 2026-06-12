# Research: sources/linux/include/linux/isa.h

## Purpose
This header defines the ISA bus driver registration API and module helper macros for legacy ISA devices.

## Important APIs and Data Structures
`struct isa_driver` contains match, probe, remove, shutdown, suspend, and resume callbacks plus a `device_driver` and device array. APIs include `isa_register_driver()` and `isa_unregister_driver()`, with `-ENODEV`/no-op stubs when `CONFIG_ISA_BUS_API` is disabled. Helper macros include `module_isa_driver()`, `module_isa_driver_with_irq()`, and `max_num_isa_dev()`.

## Control Flow
An ISA driver defines callback operations and registers a fixed number of possible devices. Module macros generate init/exit functions, and the IRQ-aware macro validates that the IRQ count matches the device count.

## Dependencies
The header depends on the device model, errno, kernel logging, module init/exit macros from surrounding includes, and `pm_message_t`.

## Integration Points
It integrates legacy ISA drivers with the Linux driver model while preserving fixed-slot probing patterns.

## Risks
The API is feature-gated; drivers must handle `-ENODEV` when the ISA bus API is unavailable. Wrong device counts can probe nonexistent I/O bases or miss real devices.

## Test/Build Signals
Builds should cover ISA bus enabled and disabled. Runtime tests should verify match/probe/remove order, module helper registration, suspend/resume callbacks, and IRQ count validation.

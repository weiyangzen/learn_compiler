# Research: sources/linux/drivers/gpio/gpiolib-acpi-quirks.c

## Purpose
This file centralizes ACPI GPIO platform quirks. It controls whether edge-triggered ACPI GPIO events should run at boot, parses module parameters that ignore selected wake or interrupt GPIOs, delays builtin GPIO event IRQ registration until late init, and applies DMI-based defaults for known machines with broken firmware behavior.

## Important APIs/Data Structures
The public helpers are `acpi_gpio_add_to_deferred_list()`, `acpi_gpio_remove_from_deferred_list()`, `acpi_gpio_need_run_edge_events_on_boot()`, and `acpi_gpio_in_ignore_list()`. `struct acpi_gpiolib_dmi_quirk` stores DMI-driven behavior: suppress initial edge events, ignore wake on selected `controller@pin` tuples, or ignore interrupts on selected tuples.

Global state includes module parameters `run_edge_events_on_boot`, `ignore_wake`, and `ignore_interrupt`, plus `acpi_gpio_deferred_req_irqs_list`, its mutex, and a completion flag used to decide whether `_AEI` IRQ registration should be deferred.

## Control Flow
Early boot calls `acpi_gpio_setup_params()` via `postcore_initcall()`. It matches the DMI table and fills default module parameter values unless the user supplied explicit values. Builtin GPIO chips that request ACPI event interrupts before late init call `acpi_gpio_add_to_deferred_list()`, which queues their list node until `acpi_gpio_handle_deferred_request_irqs()` runs as `late_initcall_sync()`. That late callback invokes `acpi_gpio_process_deferred_list()` from the core ACPI file, then marks deferral complete.

Ignore-list checks parse comma-separated strings of `controller@pin` entries and compare them against the controller name and pin. The ACPI core file calls these checks before enabling wake or registering an event IRQ.

## Dependencies
This file depends on DMI matching, module parameters, list and mutex primitives, and the declarations in `gpiolib-acpi.h`. It deliberately delegates actual IRQ request work back to `gpiolib-acpi-core.c`.

## Integration Points
The deferral API is consumed by `acpi_gpiochip_request_interrupts()` and `acpi_gpiochip_free_interrupts()`. The ignore-list API is used when building ACPI event descriptors and when computing GPIO interrupt wake capability. Kernel command-line/module parameters provide an administrative integration point for machines not covered by the DMI table.

## Risks
The ignore-list parser is intentionally simple and reports invalid syntax only once; bad parameter values may leave problematic events enabled. DMI quirks are highly hardware-specific and can trade one behavior for another, such as disabling wake from a problematic embedded controller. Deferral uses a caller-owned list node, so callers must remove the node on teardown to avoid stale deferred entries.

## Test/Build Signals
Build coverage requires `CONFIG_ACPI` with GPIO ACPI support. Runtime checks include verifying DMI-derived defaults through module parameter values, confirming deferred event IRQs register after late init, and validating that ignored `controller@pin` entries suppress wake or interrupt setup. Suspend/resume and boot-time edge-event behavior are the most relevant integration tests.

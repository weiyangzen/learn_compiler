# Research: sources/linux/drivers/platform/surface/surface_hotplug.c

## Purpose
This driver forwards Surface Book base and discrete-GPU hot-plug GPIO transitions to ACPI via DSM calls, allowing ACPI/PCIe hotplug logic to see device-check style changes even when the dGPU is in D3cold.

## Important APIs/data structures
`shps_acpi_gpios` maps named GPIOs from ACPI resources to base-presence, device-power, and device-presence interrupt/status pairs. `shps_dsm_guid` and `enum shps_dsm_fn` identify the DSM functions used for PCI entry queries and IRQ notifications. `struct shps_device` stores a mutex, GPIO descriptor, and IRQ number for each `enum shps_irq_type`.

## Control flow
Probe filters out matching ACPI devices with no GPIOs, adds the ACPI GPIO mappings, allocates `struct shps_device`, initializes each IRQ slot, and calls `shps_setup_irq()` for each hotplug signal. `shps_setup_irq()` first checks whether the corresponding DSM function exists, then gets the status GPIO, converts it to an IRQ, and registers a threaded interrupt on both edges. The IRQ handler identifies the signal by IRQ number and calls `shps_dsm_notify_irq()`, which reads the GPIO value and evaluates the DSM with that value as the argument. Probe also sends initial DSM notifications for all present IRQs. Remove disables registered IRQs and destroys the per-signal mutexes.

## Dependencies
The driver depends on ACPI DSM evaluation, ACPI GPIO mapping, gpiod consumers, IRQ threading, platform-driver binding, mutexes, and managed allocation/request helpers.

## Integration points
It binds ACPI HID `MSHW0153` as `surface_hotplug`. Its DSM callbacks are intended for firmware that will generate downstream ACPI notifications consumed by PCIe hotplug support. GPIO names and DSM function presence let one code path cover Surface Book variants with slightly different firmware capabilities.

## Risks
Correctness depends on DSM presence checks and GPIO mapping order matching firmware. Interrupts are edge-triggered and may race with remove, so remove disables IRQs before destroying locks. DSM result validation only checks for a one-byte zero buffer; unexpected firmware responses are logged but do not retry. Platforms exposing `MSHW0153` without hotplug GPIOs are explicitly rejected.

## Test/build signals
Build requires ACPI, GPIO descriptor, IRQ, and platform-driver support. Runtime signals are successful GPIO mapping, IRQ setup debug logs, DSM availability checks, initial state notifications, and error logs for GPIO read or DSM response failures.

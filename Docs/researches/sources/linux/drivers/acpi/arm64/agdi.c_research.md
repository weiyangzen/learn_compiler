# Research: sources/linux/drivers/acpi/arm64/agdi.c

## Purpose
This file implements arm64 ACPI support for AGDI, the Arm Generic Diagnostic Dump and Reset Device Interface. It turns the AGDI table into a small platform device and registers either an SDEI callback or an interrupt/NMI path that intentionally panics the system for diagnostic dump/reset handling.

## Important APIs/data structures
- `struct agdi_data` carries signaling mode, SDEI event, GSIV, and IRQ bookkeeping.
- `agdi_sdei_probe()` and `agdi_interrupt_probe()` implement the two hardware signaling modes.
- `agdi_sdei_handler()`, `agdi_interrupt_handler_nmi()`, and `agdi_interrupt_handler_irq()` are the terminal event handlers.

## Control flow
- `acpi_agdi_init()` fetches `ACPI_SIG_AGDI`, builds `agdi_data` from the table, registers a platform device, then registers the platform driver.
- Driver probe picks the interrupt path when `ACPI_AGDI_SIGNALING_MODE` is set; otherwise it registers and enables the SDEI event.
- Interrupt mode first tries `request_nmi()`, falls back to a normal IRQ if needed, and enables the chosen line.
- Remove tears down either the SDEI registration or the IRQ/NMI and unregisters the GSI.

## Dependencies
- Depends on ACPI table access, arm SDEI, GSI registration, NMI/IRQ infrastructure, and platform devices.

## Integration points
- Called from `acpi_arch_init()` when `CONFIG_ACPI_AGDI` is enabled.
- The actual response is intentionally severe: all signal handlers panic via `nmi_panic()` or `panic()`.

## Risks
- This is a crash-path feature by design; accidental event delivery will forcibly stop the kernel.
- Cleanup is best-effort for SDEI unregister because firmware may report `-EINPROGRESS`.
- Probe ordering registers the platform device before the driver, so bring-up depends on generic platform matching behavior.

## Test/build signals
- Build presence depends on `CONFIG_ACPI_AGDI`.
- Runtime diagnostics are explicit on failed SDEI registration, GSI registration, or IRQ acquisition.

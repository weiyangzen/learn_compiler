# Research: sources/linux/drivers/platform/surface/aggregator/Kconfig

## Purpose
`aggregator/Kconfig` defines configuration for the Microsoft Surface System Aggregator Module subsystem. It controls the SSAM core, optional SSAM bus support, and error-injection hooks.

## Important APIs and Data Structures
- `menuconfig SURFACE_AGGREGATOR` builds the SAM-over-SSH subsystem core and Surface Serial Hub driver.
- `config SURFACE_AGGREGATOR_BUS` enables a dedicated bus and client-device type for non-platform/non-ACPI SSAM devices; it defaults to `y` when the core is enabled.
- `config SURFACE_AGGREGATOR_ERROR_INJECTION` enables transport/communication error injection when function error injection support is available.

## Control Flow
Kconfig first requires `SERIAL_DEV_BUS` and `ACPI && !RISCV` for `SURFACE_AGGREGATOR`. If the core is enabled, optional child configs become visible. `SURFACE_AGGREGATOR_BUS` controls whether `bus.o` is included by the aggregator Makefile and whether bus registration stubs compile to real functions.

## Dependencies
- Depends on serial device bus support and ACPI.
- Selects `CRC_ITU_T`, matching SSH protocol CRC requirements.
- Error injection depends on `FUNCTION_ERROR_INJECTION`.

## Integration Points
- Included from `drivers/platform/surface/Kconfig`.
- Drives `drivers/platform/surface/aggregator/Makefile`.
- Core exports kernel interfaces used by Surface ACPI Notify, device registry, hubs, cdev, DTX, HID, battery, and thermal clients.

## Risks
- Disabling the bus can intentionally remove client-device support while keeping the core, which some higher-level modules require.
- The help text notes older SAM-over-HID Surface generations are unsupported, so enabling this option does not imply all Surface devices are covered.
- Error injection is intended for development and can simulate failures that normal users should not enable casually.

## Test and Build Signals
- Kconfig should select `CRC_ITU_T` with `SURFACE_AGGREGATOR`.
- With bus enabled, `surface_aggregator` should include `bus.o`.
- COMPILE_TEST-style builds can validate optional combinations of core, bus, and error-injection dependencies.

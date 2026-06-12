# Research: sources/linux/drivers/platform/wmi/Makefile

## Purpose
This Makefile builds the ACPI-WMI core module/object and descends into the WMI KUnit test directory.

## Important APIs/data structures
`wmi-y` aggregates `core.o`, `marshalling.o`, and `string.o` into the WMI core. `obj-$(CONFIG_ACPI_WMI) += wmi.o` gates the core on the main Kconfig symbol. `obj-y += tests/` always visits the tests directory so its own Kconfig guards can decide what to build.

## Control flow
During kbuild, enabling `CONFIG_ACPI_WMI` links the three core objects into `wmi.o`. The `tests/` subdirectory is evaluated regardless of `ACPI_WMI`, but individual test objects are conditionally built from `tests/Makefile`.

## Dependencies
The file depends on kbuild variable conventions and the Kconfig symbols defined by `drivers/platform/wmi/Kconfig` and `drivers/platform/wmi/tests/Kconfig`.

## Integration points
It connects `core.c`, `marshalling.c`, and `string.c` into one WMI core artifact. The tests directory integrates KUnit coverage for helper code that is exported with KUnit visibility.

## Risks
Adding a WMI helper source requires updating `wmi-y`; forgetting this silently omits code from the built core. Since tests are descended through `obj-y`, test Kconfig guards must remain correct to avoid unintended builds.

## Test/build signals
Expected build signals are `wmi.o` containing all three core objects under `CONFIG_ACPI_WMI` and optional KUnit test modules/objects selected from `tests/Makefile`.

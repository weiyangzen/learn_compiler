# Research: sources/linux/drivers/net/ethernet/sfc/siena/Kconfig

## Purpose
`siena/Kconfig` declares build-time configuration options for the Solarflare SFC9000 Siena driver and its optional MTD, hardware monitor, SR-IOV, and MCDI logging features.

## Important APIs/data structures
The key symbol is `CONFIG_SFC_SIENA`, a tristate option that builds the `sfc-siena` module or built-in driver. Feature symbols are `CONFIG_SFC_SIENA_MTD`, `CONFIG_SFC_SIENA_MCDI_MON`, `CONFIG_SFC_SIENA_SRIOV`, and `CONFIG_SFC_SIENA_MCDI_LOGGING`.

`SFC_SIENA` depends on `PCI` and `PTP_1588_CLOCK`, and selects `MDIO` and `CRC32`. Optional symbols gate code in the Siena source tree through `#ifdef` blocks and Makefile object selection.

## Control flow
Kconfig has declarative control flow. Enabling `SFC_SIENA` exposes the dependent feature options. MTD and hwmon options are default-enabled when their subsystem dependencies are valid and avoid built-in/module mismatch cases. SR-IOV defaults to off and depends on `PCI_IOV`. MCDI logging defaults to on when Siena is enabled.

## Dependencies
The file depends on kernel Kconfig symbols for PCI, PTP clocks, MTD, HWMON, and PCI IOV. The Makefile consumes these symbols to include optional objects.

## Integration points
`CONFIG_SFC_SIENA` drives `obj-$(CONFIG_SFC_SIENA) += sfc-siena.o` in the Siena Makefile. `CONFIG_SFC_SIENA_MTD` adds `mtd.o`; `CONFIG_SFC_SIENA_SRIOV` adds `siena_sriov.o`; `CONFIG_SFC_SIENA_MCDI_LOGGING` controls sysfs logging helpers in `efx_common.c`.

## Risks
The strict `PTP_1588_CLOCK` dependency means the driver is unavailable if PTP support is disabled. Optional default-y features can broaden the compiled surface unexpectedly when subsystem dependencies are present. Built-in/module dependency guards for MTD and HWMON prevent invalid linkage but can make options disappear depending on subsystem build mode.

## Test/build signals
Build signals are Kconfig visibility, successful `sfc-siena` compilation as built-in or module, and expected inclusion/exclusion of optional MTD, SR-IOV, hwmon, and MCDI logging code. Runtime signals include the module name `sfc-siena`, MTD devices, hwmon exposure, SR-IOV sysfs behavior, and optional `mcdi_logging` sysfs file.

# Research: sources/linux/drivers/scsi/csiostor/Kconfig

## Purpose

`Kconfig` declares the build configuration option for the Chelsio FCoE offload SCSI driver. It controls whether the `csiostor` driver is built in, built as a module, or omitted.

## Important APIs and Data Structures

- `config SCSI_CHELSIO_FCOE` defines a tristate option named `"Chelsio Communications FCoE support"`.
- Dependencies are `PCI`, `SCSI`, and `SCSI_FC_ATTRS`.
- `select FW_LOADER` ensures firmware-loading support is available when the driver is enabled.
- The help text identifies support for Chelsio T4-based 10Gb Converged Network Adapters and states that the module name is `csiostor`.

## Control Flow

Kconfig evaluation exposes the option only when PCI, SCSI, and Fibre Channel transport attributes are enabled. Selecting the option also selects firmware loader support. The chosen tristate value feeds the Makefile through `CONFIG_SCSI_CHELSIO_FCOE`, which controls compilation of `csiostor.o`.

## Dependencies

- PCI is required because the driver is a PCI adapter driver.
- SCSI is required because the driver registers SCSI hosts and devices.
- `SCSI_FC_ATTRS` is required because `csio_attr.c` registers Fibre Channel transport templates and host/rport/vport attributes.
- Firmware loader support is required by the hardware/firmware initialization paths that request firmware and configuration files.

## Integration Points

- This option is consumed by `sources/linux/drivers/scsi/csiostor/Makefile` via `obj-$(CONFIG_SCSI_CHELSIO_FCOE) += csiostor.o`.
- It gates all csiostor object files listed in the local Makefile, including hardware setup, SCSI I/O, mailbox, work-request, local-node, remote-node, interrupt, and FC attribute modules.
- User-visible module naming in help text must match the Makefile target `csiostor.o`.

## Risks

- The help text mentions T4-based adapters while the source set also contains T5/T6 firmware and chip logic; stale help text can mislead users about supported hardware.
- Missing or incorrect `SCSI_FC_ATTRS` dependency would break FC transport template compilation.
- Because the driver selects `FW_LOADER`, firmware availability becomes a runtime requirement even though Kconfig can only guarantee the loader infrastructure.

## Test and Build Signals

- Configuration tests should verify the option is hidden when PCI, SCSI, or SCSI_FC_ATTRS are disabled.
- Build tests should cover built-in and module modes and verify the module name is `csiostor`.
- Runtime readiness also depends on firmware/config files requested by `csio_hw.c`; Kconfig only ensures the loader API is present.

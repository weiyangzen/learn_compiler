# Research: sources/linux/drivers/scsi/mpt3sas/Makefile

## Purpose

This Makefile defines how the Linux kernel build system builds the `mpt3sas` driver object. It wires the Kconfig symbol `CONFIG_SCSI_MPT3SAS` to a composite `mpt3sas.o` module/built-in object and lists the source objects that make up the driver.

## Important APIs and Data Structures

- `obj-$(CONFIG_SCSI_MPT3SAS) += mpt3sas.o` is the primary kbuild rule that includes the driver only when the Kconfig option is enabled.
- `mpt3sas-y` defines the composite object members:
  - `mpt3sas_base.o`
  - `mpt3sas_config.o`
  - `mpt3sas_scsih.o`
  - `mpt3sas_transport.o`
  - `mpt3sas_ctl.o`
  - `mpt3sas_trigger_diag.o`
  - `mpt3sas_warpdrive.o`
  - `mpt3sas_debugfs.o`

## Control Flow

During kbuild evaluation, `obj-y` or `obj-m` receives `mpt3sas.o` depending on whether `CONFIG_SCSI_MPT3SAS` is built-in or modular. Kbuild then links all objects listed in `mpt3sas-y` into the final composite driver object.

The ordering expresses the link composition only. Initialization order is still governed by the C code's init/exit hooks and symbol references, but missing objects here would produce unresolved symbols or missing feature implementations.

## Dependencies

- Depends on `CONFIG_SCSI_MPT3SAS` from the sibling Kconfig file.
- Depends on kbuild composite-object semantics for `<module>-y`.
- Depends on the listed `.c` files existing in the same directory and compiling into matching `.o` files.
- The included objects imply feature dependencies: base PCI/firmware handling, config pages, SCSI host path, SAS transport, control device, trigger diagnostics, WarpDrive support, and debugfs.

## Integration Points

- Integrates with the parent kernel `drivers/scsi` build by contributing `mpt3sas.o` under the `CONFIG_SCSI_MPT3SAS` symbol.
- Brings `mpt3sas_transport.o` into the driver, which is where SAS transport callbacks and topology reporting are expected to live for this driver family.
- Includes `mpt3sas_debugfs.o`, so debugfs support is compiled as part of the driver object rather than a separate optional object in this file.
- Includes `mpt3sas_ctl.o`, connecting user/control-plane interfaces with the same composite module.

## Risks

- Any source file removed, renamed, or conditionally unavailable without updating this Makefile will break driver builds.
- Adding new C files that define required symbols without adding them to `mpt3sas-y` will cause unresolved symbols or missing behavior.
- Because every listed object is always included when the driver is enabled, optional feature code must guard itself internally if it depends on other kernel configuration symbols.
- Link-order-sensitive global initialization would be fragile; this Makefile does not document such dependencies.

## Test and Build Signals

- With `CONFIG_SCSI_MPT3SAS=m`, the build should produce `mpt3sas.ko` from all listed objects.
- With `CONFIG_SCSI_MPT3SAS=y`, the objects should link into the built-in kernel image through `mpt3sas.o`.
- With `CONFIG_SCSI_MPT3SAS` unset, none of these driver objects should be built from this Makefile.
- A clean build should report no missing object files and no unresolved symbols from omitted driver components.

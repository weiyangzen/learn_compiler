# Research: sources/linux/drivers/scsi/smartpqi/Kconfig

## Purpose

This Kconfig entry controls whether the Microchip PQI SCSI driver is built. It defines `CONFIG_SCSI_SMARTPQI` as a tristate option named "Microchip PQI Driver", documents that the module name is `smartpqi`, and points users to `Documentation/scsi/smartpqi.rst` for more information.

The file is configuration metadata only. It does not implement driver behavior, but it determines when the smartpqi objects listed in the Makefile can be compiled and linked.

## Important APIs/data structures

- `config SCSI_SMARTPQI` is the sole symbol defined here.
- The symbol is `tristate`, so it can be disabled, built in, or built as a module.
- `depends on PCI && SCSI && !S390` restricts builds to PCI-capable, SCSI-enabled kernels outside S390.
- `select SCSI_SAS_ATTRS` enables SAS transport attribute support needed by smartpqi.
- `select RAID_ATTRS` enables RAID class attributes for controller/volume reporting.
- The help text identifies supported hardware as Microchip PQI controllers and states the module name `smartpqi`.

## Control flow

Kconfig evaluation exposes this option only when `PCI` and `SCSI` are enabled and the architecture is not S390. If selected as `y` or `m`, the build system sets `CONFIG_SCSI_SMARTPQI`, which the companion Makefile uses to include `smartpqi.o` in the build. The selected SAS and RAID attribute symbols bring in support libraries expected by the driver.

There is no runtime control flow in this file.

## Dependencies

The explicit dependencies are PCI, SCSI core support, and non-S390 architecture. The selected dependencies are SCSI SAS attributes and RAID attributes. The option also depends implicitly on the smartpqi source files and documentation referenced by the Makefile/help text.

## Integration points

This file integrates with the kernel configuration menu under the SCSI driver tree. It feeds the kbuild expression `obj-$(CONFIG_SCSI_SMARTPQI)` in `smartpqi/Makefile`. The help text also integrates with user-facing kernel configuration documentation by naming the module and linking to the smartpqi documentation file.

## Risks

Changing dependencies can make smartpqi visible or hidden for architectures and configurations that the driver may not support. Removing `select SCSI_SAS_ATTRS` or `select RAID_ATTRS` can produce missing-symbol build failures or reduced sysfs/transport functionality. Overusing `select` can force support code into configurations where its own dependencies are not met, so dependency changes must be checked against the selected symbols.

The note about `aacraid` not managing smartpqi controllers is operationally important: disabling this option can leave supported controllers unmanaged even if other SCSI RAID drivers are enabled.

## Test/build signals

Configuration tests should verify that `SCSI_SMARTPQI` is unavailable when PCI or SCSI is disabled, unavailable on S390, and available as `y`/`m` otherwise. Build tests should confirm that `CONFIG_SCSI_SMARTPQI=m` produces `smartpqi.ko` and that built-in selection links the smartpqi objects. Dependency tests should confirm SAS and RAID attribute support are selected in generated `.config`.


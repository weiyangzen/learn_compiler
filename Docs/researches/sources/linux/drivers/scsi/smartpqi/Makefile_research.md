# Research: sources/linux/drivers/scsi/smartpqi/Makefile

## Purpose

This Makefile describes how the Microchip PQI SCSI driver is built. When `CONFIG_SCSI_SMARTPQI` is enabled, kbuild builds a composite object named `smartpqi.o` from the driver's implementation files.

The file is build metadata only. It has no runtime behavior, but it defines the object composition for the module or built-in driver.

## Important APIs/data structures

- `obj-$(CONFIG_SCSI_SMARTPQI) += smartpqi.o` includes the composite object when the Kconfig symbol is `y` or `m`.
- `smartpqi-objs := smartpqi_init.o smartpqi_sis.o smartpqi_sas_transport.o` lists the component objects linked into `smartpqi.o`.

The three object names imply a split between core initialization/operation, legacy SIS-mode transition logic, and SAS transport integration.

## Control flow

During kbuild evaluation, `CONFIG_SCSI_SMARTPQI=y` links `smartpqi.o` into the built-in kernel objects for this directory, while `CONFIG_SCSI_SMARTPQI=m` builds it as the `smartpqi.ko` module. Kbuild then compiles and links `smartpqi_init.c`, `smartpqi_sis.c`, and `smartpqi_sas_transport.c` into that composite object.

There is no runtime control flow in this file.

## Dependencies

The Makefile depends on the `SCSI_SMARTPQI` Kconfig symbol and on the existence of the three listed C source files in the same directory. It also depends on the broader kernel kbuild composite-object convention, where `<module>-objs` enumerates component objects for `<module>.o`.

## Integration points

This file integrates directly with `smartpqi/Kconfig`: the Kconfig symbol controls whether this Makefile contributes `smartpqi.o`. It also integrates with the broader SCSI drivers build by living under `drivers/scsi/smartpqi/` and producing the module name documented in Kconfig.

Any exported symbols or module metadata are expected to come from the listed component sources, not from this Makefile.

## Risks

Object-list changes can silently omit required functionality. For example, dropping `smartpqi_sis.o` would likely break controller startup paths that transition from SIS to PQI mode, and dropping `smartpqi_sas_transport.o` would break SAS transport integration selected by Kconfig. Renaming the composite object would change the module name promised by the Kconfig help text.

The file has no per-object conditional logic. If any listed source depends on a configuration not guaranteed by `SCSI_SMARTPQI`, build failures would need to be addressed either in Kconfig dependencies or conditional object selection.

## Test/build signals

Build tests should verify that `CONFIG_SCSI_SMARTPQI=m` emits a `smartpqi.ko` module containing all three component objects, while `CONFIG_SCSI_SMARTPQI=y` links them built-in. A disabled symbol should skip the directory contribution. A clean incremental build after touching each component source should relink `smartpqi.o`.


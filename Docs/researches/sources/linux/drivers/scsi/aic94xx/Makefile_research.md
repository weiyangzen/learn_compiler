# Research: sources/linux/drivers/scsi/aic94xx/Makefile

## Purpose
This Makefile describes how the aic94xx driver is compiled and linked into the kernel build. It maps configuration options to compiler flags and aggregates the driver implementation objects into the `aic94xx.o` module/built-in object.

## Important APIs/data structures
`ccflags-$(CONFIG_AIC94XX_DEBUG)` adds `-DASD_DEBUG -DASD_ENTER_EXIT` for debug builds. `obj-$(CONFIG_SCSI_AIC94XX) += aic94xx.o` connects the Kconfig tristate to build output. `aic94xx-y` lists the component objects: init, hardware interface, register access, SDS, sequencer, dump, SCB, device, task management, and task execution files.

## Control flow
There is no runtime control flow. During Kbuild evaluation, `CONFIG_SCSI_AIC94XX` determines whether the aggregate object is built, and `CONFIG_AIC94XX_DEBUG` determines whether debug macros compile to logging and entry/exit traces.

## Dependencies
The object list depends on local source files implementing module lifecycle, hardware setup, register I/O, firmware/flash/SDS handling, sequencer loading, dump support, SCB construction, DDB management, TMFs, and libsas task execution. It relies on Kbuild's composite-object `foo-y` convention.

## Integration points
This file is selected by the parent SCSI Makefile and consumes symbols exported by Kconfig. The debug defines alter behavior in `aic94xx.h` and conditional declarations in `aic94xx_dump.h`, while the composite object provides the symbols registered by `aic94xx_init.c`.

## Risks
The aggregate object order can matter for built-in initialization sections and unresolved local symbols; removing a file from `aic94xx-y` can break the libsas function template or hardware lifecycle. Debug flags are global to all listed objects, so debug-only code must stay guarded consistently by `#ifdef ASD_DEBUG` or compatible no-op declarations.

## Test/build signals
Build signals include successful `CONFIG_SCSI_AIC94XX=m` and `=y` builds, with and without `CONFIG_AIC94XX_DEBUG`. Link checks should verify all functions referenced in `aic94xx_init.c`'s libsas template resolve from the listed objects.

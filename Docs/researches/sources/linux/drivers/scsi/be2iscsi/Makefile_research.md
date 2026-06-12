# Research: sources/linux/drivers/scsi/be2iscsi/Makefile

## Purpose

This Makefile describes how Kbuild composes the Emulex/Broadcom be2iscsi driver object. It ties the `CONFIG_BE2ISCSI` Kconfig symbol to the final `be2iscsi.o` module or built-in object and lists the component object files.

## Important APIs/Data Structures

- `obj-$(CONFIG_BE2ISCSI) += be2iscsi.o` enables the aggregate object when the config symbol is set.
- `be2iscsi-y := be_iscsi.o be_main.o be_mgmt.o be_cmds.o` defines the linked components of the aggregate driver.

## Control Flow

There is no runtime control flow. During the build, Kbuild compiles each listed C source to an object and links them into `be2iscsi.o`. If `CONFIG_BE2ISCSI=m`, the result is a loadable module; if `CONFIG_BE2ISCSI=y`, it is linked into the kernel image.

## Dependencies

The file depends on Kbuild's composite-object conventions and on `CONFIG_BE2ISCSI` being defined by the local Kconfig fragment. The component list implies internal dependencies among `be_iscsi.c`, `be_main.c`, `be_mgmt.c`, and `be_cmds.c`.

## Integration Points

This is the build integration point for the be2iscsi directory. Reports for the listed source subset cover `be_iscsi.o` and `be_cmds.o`; this Makefile also includes `be_main.o` and `be_mgmt.o`, which provide many structs, transport registration, hardware interrupt handling, and management command helpers referenced by the listed files.

## Risks

- Removing or renaming any component object without updating this file would break the aggregate driver link.
- Some behavior visible in listed files depends on `be_main.o` and `be_mgmt.o`, so isolated source review cannot fully prove link-time symbol availability.
- There are no conditional per-generation objects; all chip-generation handling is compiled into the same aggregate object.

## Test/Build Signals

Useful signals are successful Kbuild compilation for `CONFIG_BE2ISCSI=m` and `CONFIG_BE2ISCSI=y`, with no unresolved symbols from `be_iscsi.o` or `be_cmds.o` to `be_main.o`/`be_mgmt.o`. Module builds should produce a single `be2iscsi.ko`.

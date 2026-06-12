# Research: sources/linux/drivers/scsi/fcoe/Makefile

## Purpose

`fcoe/Makefile` defines how the kernel builds the Fibre Channel over Ethernet SCSI components in this directory. It selects the FCoE initiator object and the shared libfcoe library object based on Kconfig symbols.

## Important APIs and Data Structures

The important build variables are `obj-$(CONFIG_FCOE)`, `obj-$(CONFIG_LIBFCOE)`, and `libfcoe-objs`.

`obj-$(CONFIG_FCOE) += fcoe.o` builds the main FCoE driver object when `CONFIG_FCOE` is enabled. `obj-$(CONFIG_LIBFCOE) += libfcoe.o` builds the library aggregate when `CONFIG_LIBFCOE` is enabled. `libfcoe-objs := fcoe_ctlr.o fcoe_transport.o fcoe_sysfs.o` defines the component objects linked into `libfcoe.o`.

## Control Flow

There is no runtime control flow in this file. At build time, Kbuild evaluates the selected configuration symbols and includes `fcoe.o` and/or `libfcoe.o` in the directory build. When `libfcoe.o` is selected, Kbuild links it from `fcoe_ctlr.o`, `fcoe_transport.o`, and `fcoe_sysfs.o`.

## Dependencies

The file depends on Kbuild syntax and the configuration symbols `CONFIG_FCOE` and `CONFIG_LIBFCOE`. It assumes the source directory contains `fcoe.c`, `fcoe_ctlr.c`, `fcoe_transport.c`, and `fcoe_sysfs.c` so the corresponding objects can be produced.

## Integration Points

This Makefile is included by the parent SCSI build when the kernel descends into `drivers/scsi/fcoe`. The resulting objects integrate with the broader SCSI and Fibre Channel stack through the source files named here.

`libfcoe.o` is an aggregate object, so changes to controller, transport, or sysfs implementation files are linked as one library unit when `CONFIG_LIBFCOE` is active.

## Risks

If `CONFIG_FCOE` is enabled without the expected library dependency in Kconfig, the main driver may fail to link against libfcoe symbols. This Makefile itself does not express that relationship beyond separate object selection.

Adding a new libfcoe implementation file requires updating `libfcoe-objs`; otherwise the code will not be linked even if the file exists.

Renaming any listed source file without updating the Makefile causes build failures for the selected configuration.

## Test and Build Signals

Build signals are configuration dependent: with `CONFIG_FCOE=y/m`, Kbuild should compile `fcoe.o`; with `CONFIG_LIBFCOE=y/m`, it should compile and link `libfcoe.o` from `fcoe_ctlr.o`, `fcoe_transport.o`, and `fcoe_sysfs.o`.

Useful validation is a kernel build or module build covering `CONFIG_FCOE`, `CONFIG_LIBFCOE`, both built-in, both modular, and disabled combinations.

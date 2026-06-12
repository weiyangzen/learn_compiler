# Research: sources/linux/drivers/scsi/bnx2i/Makefile

## Purpose
Defines how the bnx2i iSCSI offload driver is built by Kbuild.

## Important APIs/Data Structures
The composite object `bnx2i-y` is made from `bnx2i_init.o`, `bnx2i_hwi.o`, `bnx2i_iscsi.o`, and `bnx2i_sysfs.o`. The module or built-in target is selected by `obj-$(CONFIG_SCSI_BNX2_ISCSI) += bnx2i.o`.

## Control Flow
There is no runtime control flow. At build time, Kbuild combines the listed objects into `bnx2i.o` when `CONFIG_SCSI_BNX2_ISCSI` is enabled. The order places module/lifecycle code, hardware-interface code, iSCSI transport code, and sysfs support into one driver object.

## Dependencies
Depends on the local Kconfig symbol `CONFIG_SCSI_BNX2_ISCSI` and on the source files listed in `bnx2i-y`. Those files include CNIC, libiscsi, SCSI transport, PCI, and Broadcom hardware headers.

## Integration Points
This Makefile is the build integration point between the Kconfig option and the bnx2i source files. `bnx2i_init.o` provides `module_init`/`module_exit`, `bnx2i_hwi.o` provides CNIC callbacks and firmware queue handling, and the other objects provide transport and sysfs behavior.

## Risks
Removing or reordering objects can cause unresolved symbols or missing module entry points. Adding a new bnx2i source file requires updating `bnx2i-y`; otherwise the code may compile independently but not link into the driver. The Makefile does not express feature-specific conditionals, so all listed implementation files must build under every enabled bnx2i configuration.

## Test/Build Signals
Build with `CONFIG_SCSI_BNX2_ISCSI=m` should produce one `bnx2i.ko` containing symbols from all four objects. Build with `=y` should link the same composite object into the kernel. Linker failures around CNIC callbacks, iSCSI transport symbols, or sysfs groups are the primary signal that this object list is out of sync.

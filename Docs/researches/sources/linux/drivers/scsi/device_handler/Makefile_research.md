# Research: sources/linux/drivers/scsi/device_handler/Makefile

## Purpose
This Makefile connects the SCSI device-handler Kconfig symbols to their implementation objects. It is the build glue for the RDAC, HP/COMPAQ MSA, EMC CLARiiON, and ALUA device handlers.

## Important APIs/Data Structures
- `obj-$(CONFIG_SCSI_DH_RDAC) += scsi_dh_rdac.o`
- `obj-$(CONFIG_SCSI_DH_HP_SW) += scsi_dh_hp_sw.o`
- `obj-$(CONFIG_SCSI_DH_EMC) += scsi_dh_emc.o`
- `obj-$(CONFIG_SCSI_DH_ALUA) += scsi_dh_alua.o`

## Control Flow
There is no runtime flow. During kernel build, Kbuild evaluates each `CONFIG_SCSI_DH_*` symbol. A built-in `y` links the object into the kernel image; a module `m` builds a loadable module; disabled options omit the object.

## Dependencies
The file depends on symbols defined in `device_handler/Kconfig` and on the presence of the four C source files in the same directory. The resulting objects depend on the SCSI mid-layer and device-handler APIs.

## Integration Points
- Consumes the configuration contract from `Kconfig`.
- Provides build outputs that register handlers through `scsi_register_device_handler()`.
- Integrates with top-level SCSI driver Makefiles through Kbuild directory traversal.

## Risks
- Symbol/object mismatches would silently omit a selected handler or build the wrong source.
- There is no shared object for common handler code, so each implementation must independently track SCSI device-handler API changes.
- Module names follow object names, which matters for initramfs and multipath boot packaging.

## Test/Build Signals
- Enabling each `CONFIG_SCSI_DH_*` option should compile the corresponding object without requiring unrelated handlers.
- `make modules` should emit module artifacts for tristate `m` selections.
- A build log should show only selected handler objects from this directory.

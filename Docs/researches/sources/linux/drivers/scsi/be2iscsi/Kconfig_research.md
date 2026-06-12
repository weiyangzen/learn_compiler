# Research: sources/linux/drivers/scsi/be2iscsi/Kconfig

## Purpose

This Kconfig fragment defines the `BE2ISCSI` build option for the Emulex/Broadcom BladeEngine iSCSI offload driver. It controls whether the driver is unavailable, built into the kernel, or built as a module.

## Important APIs/Data Structures

- `config BE2ISCSI` declares a tristate option named `Emulex 10Gbps iSCSI - BladeEngine 2`.
- `depends on PCI && SCSI && NET` restricts the option to kernels with PCI, SCSI, and networking support.
- `select SCSI_ISCSI_ATTRS`, `select ISCSI_BOOT_SYSFS`, and `select IRQ_POLL` force required support libraries/features.
- The help text identifies the driver as implementing iSCSI functionality for Emulex 10Gbps BladeEngine 2 storage adapters.

## Control Flow

There is no runtime control flow. At configuration time, enabling `BE2ISCSI` causes Kbuild to compile the be2iscsi object through the local Makefile. The selected symbols ensure the SCSI transport attributes, iSCSI boot sysfs support, and IRQ polling infrastructure are present when the driver is built.

## Dependencies

The dependencies are kernel subsystems rather than C includes: PCI device enumeration, SCSI host/transport infrastructure, and networking. The selected symbols are required by the implementation files in this directory, especially the iSCSI transport interface and IRQ polling paths.

## Integration Points

This file integrates the driver into the kernel configuration menu under SCSI drivers. Its symbol is consumed by `Makefile` as `obj-$(CONFIG_BE2ISCSI)`, and the selected options provide build-time availability for APIs used in `be_iscsi.c`, `be_main.c`, `be_mgmt.c`, and `be_cmds.c`.

## Risks

- `select` bypasses dependency prompts for selected symbols, so the selected features must remain valid for all `PCI && SCSI && NET` configurations.
- The prompt and help text mention BladeEngine 2 specifically, while the code contains generation checks for later BE/Skyhawk-style variants; wording may lag hardware support.
- Missing dependency declarations would surface as compile failures only when unusual minimal configs enable this option.

## Test/Build Signals

Configuration tests should verify `BE2ISCSI=m` and `BE2ISCSI=y` both select the required symbols and cause the be2iscsi objects to build. A negative config with one of `PCI`, `SCSI`, or `NET` disabled should hide or disable this option.

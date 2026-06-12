# Research: sources/linux/drivers/scsi/snic/Makefile

## Purpose
This Makefile declares how the Cisco `snic` SCSI NIC driver is built as a composite kernel object under `CONFIG_SCSI_SNIC`. It is the local build manifest for the source subset.

## Important APIs/Data Structures
The important build variables are `obj-$(CONFIG_SCSI_SNIC) += snic.o`, `snic-y`, and `snic-$(CONFIG_SCSI_SNIC_DEBUG_FS)`. `snic-y` lists the mandatory objects: attributes, main PCI/SCSI glue, resources, interrupts, control, IO allocation/queueing, SCSI command handling, discovery, vNIC CQ/interrupt/device helpers, and `vnic_wq.o`.

## Control Flow
There is no runtime control flow. Build control flow is Kbuild-driven: when `CONFIG_SCSI_SNIC=y` or `m`, Kbuild links the objects in `snic-y` into `snic.o`; when debugfs support is also enabled, `snic_debugfs.o` and `snic_trc.o` are added.

## Dependencies
The Makefile depends on surrounding kernel Kbuild configuration symbols and on source files adjacent to it. It names `vnic_wq.o`, which is not part of this work item but is required by the listed files that call `svnic_wq_*` helpers.

## Integration Points
This file integrates the `snic` driver with the kernel SCSI drivers build. It also controls whether trace/debugfs implementation files participate in compilation.

## Risks
Several listed headers and C files refer to files outside the requested research list, including `vnic_wq.h`, `vnic_resource.h`, `vnic_stats.h`, `vnic_snic.h`, and `wq_enet_desc.h`; the Makefile confirms some are mandatory build dependencies. Debugfs code receives build coverage only under `CONFIG_SCSI_SNIC_DEBUG_FS`.

## Test/Build Signals
Primary build signals are successful compilation of `snic.o` with `CONFIG_SCSI_SNIC` and a second build with `CONFIG_SCSI_SNIC_DEBUG_FS` to cover `snic_debugfs.o` and `snic_trc.o`. Link-time failures would expose missing external helpers or mismatched prototypes.

# Research: sources/linux/drivers/scsi/qla2xxx/Makefile

## Purpose

`Makefile` declares how the qla2xxx driver directory is built. It aggregates the many implementation units into the main `qla2xxx.o` driver object and conditionally builds the optional target-mode module object.

## Important APIs/Data Structures

- `qla2xxx-y` lists the object files linked into the composite qla2xxx driver.
- `obj-$(CONFIG_SCSI_QLA_FC) += qla2xxx.o` connects the main driver object to the Kconfig symbol.
- `obj-$(CONFIG_TCM_QLA2XXX) += tcm_qla2xxx.o` connects the target fabric module object to its Kconfig symbol.

## Control Flow

Build flow is controlled by Kbuild:

- If `CONFIG_SCSI_QLA_FC` is enabled, Kbuild builds `qla2xxx.o` from the object list in `qla2xxx-y`.
- The composite object includes core OS/probe, initialization, mailbox, IOCB, interrupt, generic services, debug, flash/support, attributes, NPIV/midlayer, debugfs, BSG, network/adapter-family support, target hooks, template support, NVMe FC, and EDIF code.
- If `CONFIG_TCM_QLA2XXX` is enabled, Kbuild also builds `tcm_qla2xxx.o` as a separate object/module.

## Dependencies

- The Makefile depends on the Kconfig symbols `CONFIG_SCSI_QLA_FC` and `CONFIG_TCM_QLA2XXX`.
- It expects all listed source units to exist and compile together as a single composite driver: `qla_os.o`, `qla_init.o`, `qla_mbx.o`, `qla_iocb.o`, `qla_isr.o`, `qla_gs.o`, `qla_dbg.o`, `qla_sup.o`, `qla_attr.o`, `qla_mid.o`, `qla_dfs.o`, `qla_bsg.o`, `qla_nx.o`, `qla_mr.o`, `qla_nx2.o`, `qla_target.o`, `qla_tmpl.o`, `qla_nvme.o`, and `qla_edif.o`.

## Integration Points

- `qla_attr.o` provides the sysfs and FC transport hooks used by the main driver object.
- `qla_bsg.o` provides BSG request and timeout handlers used by the FC transport template.
- `qla_target.o` is included in the main driver even though the target fabric module is separately selected by `CONFIG_TCM_QLA2XXX`.
- `qla_nvme.o` and `qla_edif.o` show that NVMe FC and encryption/authentication-related features are built as part of the main driver when the driver itself is enabled.

## Risks

- A link failure in any listed object breaks the whole `qla2xxx.o` composite build.
- Feature-specific code included unconditionally in `qla2xxx-y` must self-guard with preprocessor or runtime capability checks when optional subsystems are absent.
- Reordering usually has little effect in Kbuild, but adding/removing objects changes symbol availability across the whole driver.
- The target fabric module object is not part of `qla2xxx-y`; code shared between it and the main driver must be exported or otherwise linked correctly.

## Test/Build Signals

- Successful `CONFIG_SCSI_QLA_FC=m` builds should emit `qla2xxx.ko`.
- Successful `CONFIG_TCM_QLA2XXX=m` builds should emit the target fabric module in addition to the main qla2xxx driver.
- Undefined symbol errors would likely point to missing object entries in `qla2xxx-y` or incorrect conditional compilation around optional features.
- The presence of `qla_attr.o` and `qla_bsg.o` in the object list is the build signal that sysfs/transport attributes and BSG passthrough support are compiled into the main driver.


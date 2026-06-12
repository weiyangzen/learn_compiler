# Research: sources/linux/drivers/scsi/qla4xxx/Kconfig

## Purpose
This Kconfig entry exposes the qla4xxx iSCSI HBA driver as `SCSI_QLA_ISCSI`. It controls whether support for QLogic ISP4XXX, ISP82XX, and ISP83XX iSCSI adapters is built.

## Important APIs/data structures
The only symbol is `config SCSI_QLA_ISCSI`, a tristate option named "QLogic ISP4XXX and ISP82XX host adapter family support". It depends on `PCI`, `SCSI`, and `NET`, and selects `SCSI_ISCSI_ATTRS` plus `ISCSI_BOOT_SYSFS`.

## Control flow
There is no runtime control flow. At configuration time, enabling the symbol makes the qla4xxx objects eligible for built-in or module compilation through the driver Makefile.

## Dependencies
The dependency set ensures PCI device probing, SCSI host integration, and network/iSCSI transport support are present. The selected symbols provide iSCSI transport attributes and boot-session sysfs integration used elsewhere in the driver.

## Integration points
The Makefile consumes `CONFIG_SCSI_QLA_ISCSI` to build `qla4xxx.o`. Driver source files then rely on the selected iSCSI transport and boot sysfs APIs for host attributes, sessions, BSG, and boot target metadata.

## Risks
If dependencies or selected symbols are weakened, source files including SCSI, iSCSI, BSG, or boot sysfs APIs may fail to compile. Help text must stay aligned with supported PCI device families as qla4xxx hardware support changes.

## Test/build signals
Configuration signals include the option appearing only when PCI, SCSI, and NET are enabled. Build signals are successful `m` and `y` builds of `CONFIG_SCSI_QLA_ISCSI` and correct inclusion of qla4xxx objects in the kernel or module.

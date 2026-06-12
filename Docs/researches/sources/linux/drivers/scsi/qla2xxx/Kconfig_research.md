# Research: sources/linux/drivers/scsi/qla2xxx/Kconfig

## Purpose

`Kconfig` defines the configuration surface for the QLogic qla2xxx Fibre Channel driver and its optional target-mode fabric module. It controls whether the host adapter driver is built, which kernel subsystems must be present, and whether target-mode debug support is exposed.

## Important APIs/Data Structures

- `config SCSI_QLA_FC` is a tristate option named "QLogic QLA2XXX Fibre Channel Support".
- `config TCM_QLA2XXX` is a tristate option for the target-core fabric module on QLogic 24xx and newer target-mode-capable HBAs.
- `config TCM_QLA2XXX_DEBUG` is a boolean nested under `if TCM_QLA2XXX`; it enables additional debug code, described as including a SCSI command jammer.
- The help text lists firmware filenames expected through the firmware loader for ISP 21xx, 22xx, 23xx/63xx, 24xx/54xx, and 25xx adapters.

## Control Flow

Kconfig has declarative build-time flow:

- Enabling `SCSI_QLA_FC` requires PCI, I/O port support, SCSI, and Fibre Channel transport attributes.
- The `depends on NVME_FC || !NVME_FC` expression keeps the driver selectable regardless of NVMe FC state while preserving Kconfig dependency evaluation around the symbol.
- `SCSI_QLA_FC` selects `FW_LOADER` and `BTREE`.
- Enabling `TCM_QLA2XXX` requires `SCSI_QLA_FC`, `TARGET_CORE`, and `LIBFC`, and also selects `BTREE`.
- `TCM_QLA2XXX_DEBUG` is visible only when `TCM_QLA2XXX` is enabled.

## Dependencies

- Core dependencies: `PCI`, `HAS_IOPORT`, `SCSI`, and `SCSI_FC_ATTRS`.
- Firmware dependency selected by the driver: `FW_LOADER`.
- Data structure support selected by the driver and target module: `BTREE`.
- Optional target mode dependencies: `TARGET_CORE` and `LIBFC`.
- Optional NVMe FC relationship is represented by `NVME_FC || !NVME_FC`, which does not force NVMe support on or off.

## Integration Points

- The `SCSI_QLA_FC` symbol drives the `qla2xxx.o` object selection in the colocated Makefile.
- The `TCM_QLA2XXX` symbol drives `tcm_qla2xxx.o` object selection.
- The firmware filenames named in help text are the user/admin-visible firmware artifacts expected to be present in the linux-firmware tree.
- The target-mode options integrate this driver with the kernel target core and libfc infrastructure.

## Risks

- Because `SCSI_QLA_FC` is tristate, build coverage should include built-in and module configurations; missing exports can appear only in one mode.
- Firmware loader selection does not guarantee firmware files exist on the target system, so runtime probe can still fail despite a successful build.
- The target fabric module depends on both the initiator driver and target-core stack; partial configurations can hide target-mode code from build testing.
- The debug option changes compiled code paths for target mode and should not be assumed covered by normal non-debug builds.

## Test/Build Signals

- `CONFIG_SCSI_QLA_FC=m` should produce a qla2xxx module from the Makefile object list.
- `CONFIG_SCSI_QLA_FC=y` should link the same driver built-in.
- `CONFIG_TCM_QLA2XXX=m/y` should build `tcm_qla2xxx.o` only when its dependencies are satisfied.
- Probe-time logs about missing firmware would validate the help text's firmware-loader dependency path, while successful adapter initialization validates that the configured transport dependencies are present.


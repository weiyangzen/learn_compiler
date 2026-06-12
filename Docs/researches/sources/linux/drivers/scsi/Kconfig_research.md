# Research: sources/linux/drivers/scsi/Kconfig

## Purpose

`drivers/scsi/Kconfig` defines the Linux SCSI configuration menu. It exposes core SCSI support, peripheral device drivers, transport classes, low-level host adapter drivers, pseudo/test drivers, architecture-specific adapters, and included subdirectory Kconfig files.

For this work item, the most relevant integration is the BusLogic/FlashPoint configuration. `SCSI_BUSLOGIC` enables the BusLogic SCSI driver, while `SCSI_FLASHPOINT` optionally adds FlashPoint SCCB Manager support to that driver.

## Important APIs/data structures

- `config SCSI_MOD`, `SCSI_COMMON`, and `SCSI` establish the core SCSI module/configuration symbols. `SCSI` selects support such as `SCSI_DMA`, `SG_POOL`, and `SCSI_COMMON`.
- Peripheral symbols include `BLK_DEV_SD`, `CHR_DEV_ST`, `BLK_DEV_SR`, `CHR_DEV_SG`, `BLK_DEV_BSG`, `CHR_DEV_SCH`, and `SCSI_ENCLOSURE`.
- Diagnostic and core behavior symbols include `SCSI_PROC_FS`, `SCSI_LIB_KUNIT_TEST`, `SCSI_CONSTANTS`, `SCSI_LOGGING`, `SCSI_SCAN_ASYNC`, and `SCSI_PROTO_TEST`.
- Transport symbols include `SCSI_SPI_ATTRS`, `SCSI_FC_ATTRS`, `SCSI_ISCSI_ATTRS`, `SCSI_SAS_ATTRS`, and `SCSI_SRP_ATTRS`.
- `menuconfig SCSI_LOWLEVEL` gates the bulk of host adapter options behind `SCSI_LOWLEVEL && SCSI`.
- `SCSI_BUSLOGIC` is a tristate depending on `SCSI && PCI && HAS_IOPORT`; its module name is documented as `BusLogic`.
- `SCSI_FLASHPOINT` is a bool depending on `SCSI_BUSLOGIC && PCI && HAS_IOPORT`; it adds FlashPoint code to the BusLogic driver.
- Many `source` statements delegate detailed configuration to subdirectories such as `libsas`, `aic7xxx`, `aic94xx`, `hisi_sas`, `mvsas`, `esas2r`, `megaraid`, `mpt3sas`, `mpi3mr`, `smartpqi`, `qla2xxx`, `qla4xxx`, `qedi`, `qedf`, `elx`, `arm`, `csiostor`, `pcmcia`, and `device_handler`.

## Control flow

The file opens the top-level `"SCSI device support"` menu, declares hidden/base symbols first, then exposes the main `SCSI` option. Once `SCSI` is enabled, users can select peripheral support and diagnostics.

The `"SCSI Transports"` submenu defines transport attribute classes before low-level drivers. This matters because transport objects are built before host adapter drivers in the Makefile.

`menuconfig SCSI_LOWLEVEL` introduces low-level driver selection. Inside `if SCSI_LOWLEVEL && SCSI`, the file lists network/iSCSI support, RAID and PCI adapters, legacy adapters, virtualized SCSI frontends, Fibre Channel support, vendor driver submenus, architecture-specific drivers, pseudo drivers, and device-handler inclusions.

The BusLogic block appears in the low-level section. Selecting `SCSI_BUSLOGIC` enables the BusLogic driver. Selecting `SCSI_FLASHPOINT` underneath it includes the additional FlashPoint SCCB Manager code for BusLogic FlashPoint adapters.

The file ends by sourcing device handler configuration and closing the top-level menu.

## Dependencies

- The top-level SCSI options depend primarily on `BLOCK`; low-level host support depends on `SCSI`.
- Many options add bus or subsystem requirements such as `PCI`, `HAS_IOPORT`, `INET`, `NET`, `SCSI_SPI_ATTRS`, `SCSI_FC_ATTRS`, `SCSI_SAS_ATTRS`, `ENCLOSURE_SERVICES`, or architecture symbols.
- Several options `select` helper symbols, for example `SCSI` selects `SCSI_DMA` when `HAS_DMA`, and transport or RAID drivers select their required attribute classes.
- Included subdirectory Kconfig files must exist relative to the kernel tree and must define the symbols that the Makefile later uses.
- `SCSI_FLASHPOINT` depends on `SCSI_BUSLOGIC`, so it cannot be selected as an independent module/object.

## Integration points

- `Makefile` consumes the symbols defined here with `obj-$(CONFIG_...)` and composite object rules. For example, `CONFIG_SCSI_BUSLOGIC` maps to `BusLogic.o`; `CONFIG_BLK_DEV_SD` maps to `sd_mod.o`; transport symbols map to their transport objects.
- `FlashPoint.c` is controlled by `CONFIG_SCSI_FLASHPOINT`; the Kconfig help explains that FlashPoint support is included in the BusLogic driver and is only available for 32-bit x86 configurations.
- SCSI core feature symbols such as `SCSI_CONSTANTS`, `SCSI_DMA`, `SCSI_NETLINK`, `SCSI_PROC_FS`, `BLK_DEV_BSG`, `SYSCTL`, and `PM` are used by the Makefile to include optional pieces in `scsi_mod`.
- Submenus sourced here are integration boundaries for vendor or subsystem-specific driver directories.

## Risks

- Dependency mismatches between Kconfig and Makefile can expose unbuildable symbols or omit required objects. BusLogic/FlashPoint is a notable case because `SCSI_FLASHPOINT` has no direct Makefile object and must be handled by BusLogic build logic.
- `select` bypasses dependency prompts, so selected helper symbols must remain valid under all selecting configurations.
- Help text can become stale relative to architecture restrictions or module names. The BusLogic help mentions 32-bit x86 FlashPoint support, while the visible dependency line only states `SCSI_BUSLOGIC && PCI && HAS_IOPORT`.
- Large low-level menus with many sourced files can introduce hidden ordering assumptions; transport and library symbols need to be available before dependent drivers.
- Changing core symbols such as `SCSI`, `SCSI_MOD`, or `SCSI_COMMON` has wide build impact across peripheral, transport, and host drivers.

## Test/build signals

- `make menuconfig`, `make olddefconfig`, or equivalent Kconfig processing should parse the file and every sourced sub-Kconfig without warnings.
- A configuration with `CONFIG_SCSI=y` should expose SCSI peripheral, transport, and low-level menus; disabling `SCSI_LOWLEVEL` should hide the host adapter block.
- A configuration with `CONFIG_SCSI_BUSLOGIC=m` should produce the `BusLogic` module. Enabling `CONFIG_SCSI_FLASHPOINT=y` should compile the BusLogic driver with FlashPoint support.
- Kconfig dependency testing should verify that `SCSI_FLASHPOINT` cannot be selected without `SCSI_BUSLOGIC`, `PCI`, and `HAS_IOPORT`.
- Core build coverage should include both built-in and modular SCSI configurations because `SCSI_MOD`, `SCSI`, and transport attributes have different link-order implications.

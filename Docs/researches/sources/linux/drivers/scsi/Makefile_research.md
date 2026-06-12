# Research: sources/linux/drivers/scsi/Makefile

## Purpose

`drivers/scsi/Makefile` maps SCSI Kconfig symbols to objects and subdirectories for the kernel build. It encodes the SCSI link order, builds the SCSI core composite object, adds transport classes and host adapter drivers, wires peripheral drivers, and defines generated/cleaned files for SCSI support code.

For the FlashPoint-related files in this work item, the key point is that `CONFIG_SCSI_BUSLOGIC` builds `BusLogic.o`; there is no independent `FlashPoint.o` entry. FlashPoint support is controlled through BusLogic build integration and the `CONFIG_SCSI_FLASHPOINT` preprocessor path in `FlashPoint.c`.

## Important APIs/data structures

- `obj-$(CONFIG_...) += ...` lines are the main Kbuild interface, adding objects or subdirectories when Kconfig symbols are enabled.
- `scsi_mod-y` and `scsi_mod-$(CONFIG_...)` define the composite contents of `scsi_mod.o`.
- `sd_mod-objs` and `sr_mod-objs` define composite objects for disk and CD-ROM SCSI peripheral modules.
- `CFLAGS_aha152x.o` and `CFLAGS_ncr53c8xx.o` provide per-object compiler flags.
- `clean-files` lists generated firmware/script headers removed by `make clean`.
- `quiet_cmd_bflags` and `cmd_bflags` define a generated `scsi_devinfo_tbl.c` rule from `include/scsi/scsi_devinfo.h`.
- The optional `GENERATE_FIRMWARE` block generates `53c700_d.h` and `53c700_u.h` from `53c700.scr` with `script_asm.pl`.

## Control flow

The file begins with comments documenting a required link order: SCSI core first, host bus adapter drivers next, and peripheral drivers last. The object declarations follow that structure.

Core and support objects are added first: `scsi_mod.o`, `scsi_common.o`, RAID attributes, protocol test support, transport attributes, SAS library/device handlers, and Fibre Channel/iSCSI support libraries.

Low-level host adapter and subsystem drivers come next. This includes architecture-specific adapters, vendor PCI/SCSI adapters, subdirectories for larger drivers, and virtualized storage frontends. The BusLogic driver is wired here as `obj-$(CONFIG_SCSI_BUSLOGIC) += BusLogic.o`.

Peripheral drivers and enclosure support are added after host drivers: `st.o`, `sd_mod.o`, `sr_mod.o`, `sg.o`, `ch.o`, and `ses.o`. `scsi_debug.o` is intentionally last so real devices probe earlier.

The lower section defines composite object membership for `scsi_mod`, `sd_mod`, and `sr_mod`; special flags for `ncr53c8xx`; generated file dependencies; and the optional firmware generation recipe.

## Dependencies

- Kconfig symbols from `drivers/scsi/Kconfig` determine nearly every object included by this Makefile.
- Kbuild composite-object semantics are required for `scsi_mod-y`, `sd_mod-objs`, and `sr_mod-objs`.
- Several object lines intentionally include shared support objects with drivers, such as `esp_scsi.o`, `53c700.o`, `wd33c93.o`, `libiscsi.o`, and `libiscsi_tcp.o`.
- The generated `scsi_devinfo_tbl.c` rule depends on `include/scsi/scsi_devinfo.h` and Kbuild's `if_changed` infrastructure.
- The optional 53c700 firmware generation path depends on Perl, `53c700.scr`, and `script_asm.pl`, but it is disabled unless `GENERATE_FIRMWARE` is uncommented.

## Integration points

- `Kconfig` exposes symbols such as `CONFIG_SCSI`, `CONFIG_SCSI_BUSLOGIC`, `CONFIG_BLK_DEV_SD`, `CONFIG_SCSI_SPI_ATTRS`, and `CONFIG_SCSI_DEBUG`; this Makefile consumes those symbols to produce objects.
- `FlashPoint.c` integrates indirectly through `BusLogic.o` and `CONFIG_SCSI_FLASHPOINT`; the Makefile does not list a separate FlashPoint object.
- SCSI core source files such as `scsi.o`, `hosts.o`, `scsi_ioctl.o`, `scsicam.o`, `scsi_error.o`, `scsi_lib.o`, `scsi_scan.o`, `scsi_sysfs.o`, `scsi_devinfo.o`, `scsi_trace.o`, and `scsi_logging.o` are linked into `scsi_mod.o`.
- Optional core features add `constants.o`, `scsi_lib_dma.o`, `scsi_netlink.o`, `scsi_sysctl.o`, `scsi_proc.o`, `scsi_debugfs.o`, `scsi_pm.o`, `scsi_dh.o`, and `scsi_bsg.o`.
- Subdirectories such as `aic7xxx/`, `megaraid/`, `mpt3sas/`, `mpi3mr/`, `qla2xxx/`, `qla4xxx/`, `libsas/`, and `device_handler/` are handed off to their own build files.

## Risks

- The documented link order is behaviorally important. Moving core, transport, HBA, or peripheral entries can change initialization order for built-in kernels.
- Shared helper objects appear in multiple configuration lines. Incorrect symbol combinations could duplicate or omit required support if a dependency changes.
- There is no `obj-$(CONFIG_SCSI_FLASHPOINT)` line, so maintainers must preserve the BusLogic-level inclusion path; otherwise enabling `SCSI_FLASHPOINT` would not compile `FlashPoint.c`.
- Generated files such as `scsi_devinfo_tbl.c` and optional 53c700 headers depend on precise paths and Kbuild rules; stale generated files can hide dependency errors.
- Per-object CFLAGS affect legacy drivers and may be easy to break during cleanup because they are not visible in the source file itself.

## Test/build signals

- A build with `CONFIG_SCSI=y|m` should produce `scsi_mod.o` with required core members and optional members matching enabled feature symbols.
- Enabling `CONFIG_SCSI_BUSLOGIC` should compile/link `BusLogic.o`; enabling `CONFIG_SCSI_FLASHPOINT` should be validated through BusLogic compilation rather than by expecting a separate `FlashPoint.o`.
- Peripheral configurations should build expected module names: `sd_mod`, `sr_mod`, `st`, `sg`, `ch`, and `ses` when their symbols are enabled.
- `make clean` should remove `53c700_d.h` and `53c700_u.h`; if firmware generation is enabled, those headers should be regenerated from the script and source.
- The `scsi_devinfo_tbl.c` generated rule should rerun when `include/scsi/scsi_devinfo.h` changes and should create `BLIST_FLAG_NAME(...)` entries from `BLIST_*` defines.

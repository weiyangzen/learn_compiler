# Research: sources/linux/drivers/scsi/mpt3sas/Kconfig

## Purpose

This Kconfig file defines the build-time configuration surface for the `mpt3sas` SCSI driver. It exposes the main `SCSI_MPT3SAS` tristate option, scatter-gather sizing knobs for SAS 2.0 and SAS 3.0 adapters, and a legacy `SCSI_MPT2SAS` compatibility option that selects the unified MPT3SAS driver.

## Important APIs and Data Structures

- `config SCSI_MPT3SAS` is the primary tristate driver option for LSI/Broadcom MPT Fusion SAS 3.0 and SAS 2.0 PCIe HBAs.
- `config SCSI_MPT2SAS_MAX_SGE` is an integer option, range 16-256, default 128, controlling the maximum SGE count for SAS 2.0 I/O.
- `config SCSI_MPT3SAS_MAX_SGE` is the equivalent integer option for SAS 3.0 I/O.
- `config SCSI_MPT2SAS` is a dummy legacy tristate that defaults to `n`, depends on PCI and SCSI, and selects `SCSI_MPT3SAS`.
- Dependency/select clauses are the operational interface: `depends on PCI && SCSI`, `select SCSI_SAS_ATTRS`, `select RAID_ATTRS`, and `select IRQ_POLL`.

## Control Flow

Kconfig evaluation starts with the user or defconfig selecting `SCSI_MPT3SAS`. If enabled as built-in or module, it makes the driver eligible for compilation and automatically selects SAS transport attributes, RAID attributes, and IRQ polling support.

The two max-SGE options are visible only when PCI, SCSI, and `SCSI_MPT3SAS` are enabled. Their configured values are expected to feed preprocessor symbols used by the driver sources to size scatter-gather resources.

If an older configuration selects `SCSI_MPT2SAS`, Kconfig also selects `SCSI_MPT3SAS`, preserving compatibility while steering builds toward the unified driver implementation.

## Dependencies

- Requires generic kernel `PCI` and `SCSI` support for the main driver and legacy compatibility option.
- Selects `SCSI_SAS_ATTRS`, tying the driver to Linux SAS transport attribute support.
- Selects `RAID_ATTRS`, enabling RAID-class sysfs/interface support used by the driver.
- Selects `IRQ_POLL`, indicating the driver depends on interrupt polling infrastructure.
- The help text and option names imply integration with C preprocessor conditionals generated into `include/generated/autoconf.h`.

## Integration Points

- `CONFIG_SCSI_MPT3SAS` is consumed by the local `Makefile` to build `mpt3sas.o`.
- `CONFIG_SCSI_MPT2SAS_MAX_SGE` and `CONFIG_SCSI_MPT3SAS_MAX_SGE` are compile-time tuning inputs for mpt3sas resource sizing.
- `CONFIG_SCSI_MPT2SAS` keeps old build configurations from silently losing driver support after the MPT2SAS path was folded into MPT3SAS.
- Selected SAS and RAID attribute options enable upper-layer interfaces that transport and RAID-related driver files rely on.

## Risks

- Lowering max SGE values reduces per-controller memory but can reduce maximum I/O segmentation capacity and expose assumptions in queue or command-building code.
- Increasing max SGE values up to 256 must match the driver and firmware allocation paths; mismatched sizing can cause build-time or runtime resource issues.
- The legacy `SCSI_MPT2SAS` symbol is a compatibility alias only. Users expecting a separate mpt2sas object may be surprised that it selects the mpt3sas driver instead.
- Because this file uses `select`, enabling `SCSI_MPT3SAS` can force supporting subsystems on even if a minimal configuration did not explicitly request them.

## Test and Build Signals

- Kernel configuration should show `CONFIG_SCSI_MPT3SAS=y` or `m` when the driver is enabled.
- Enabling `CONFIG_SCSI_MPT2SAS` should result in `CONFIG_SCSI_MPT3SAS` also being enabled.
- Config tests should verify both max-SGE options reject values outside 16-256 and default to 128.
- Build validation should confirm the local `Makefile` compiles `mpt3sas.o` only when `CONFIG_SCSI_MPT3SAS` is enabled.

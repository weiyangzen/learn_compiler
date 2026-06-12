# Research: sources/linux/drivers/scsi/mvsas/Kconfig

## Purpose
Defines kernel configuration options for the Marvell 88SE64xx/88SE94xx SAS/SATA driver.

## Important APIs/Data Structures
Defines `CONFIG_SCSI_MVSAS` as a tristate driver option, `CONFIG_SCSI_MVSAS_DEBUG` as a debug build switch, and `CONFIG_SCSI_MVSAS_TASKLET` as an interrupt tasklet mode switch.

## Control Flow
There is no runtime control flow. Kconfig selection controls whether the driver builds, whether debug logging is compiled with `MV_DEBUG`, and whether interrupt handling uses the optional tasklet path in `mv_init.c`.

## Dependencies
`SCSI_MVSAS` depends on `PCI && HAS_IOPORT`, selects `SCSI_SAS_LIBSAS`, and selects `FW_LOADER`. The debug and tasklet options depend on `SCSI_MVSAS`.

## Integration Points
Consumed by the kernel build system and the local Makefile. The tasklet option controls conditional compilation in the driver's interrupt path, and the debug option controls the `ccflags` definition in `mvsas/Makefile`.

## Risks
`SCSI_MVSAS_DEBUG` defaults to enabled, which can increase console noise. `SCSI_MVSAS_TASKLET` changes interrupt execution context and may expose races different from direct ISR processing. The driver cannot be selected on systems without PCI or I/O port support.

## Test/Build Signals
Build-matrix coverage should include `SCSI_MVSAS=m/y`, debug enabled/disabled, and tasklet enabled/disabled. Dependency tests should verify `libsas` and firmware loader symbols are available when the driver is selected.

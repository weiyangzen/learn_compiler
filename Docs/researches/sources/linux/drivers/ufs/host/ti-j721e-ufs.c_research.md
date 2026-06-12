# Research: sources/linux/drivers/ufs/host/ti-j721e-ufs.c

## Purpose
This is the TI J721E UFS subsystem glue driver. It programs a small TI wrapper register block, releases the UFS slave/PCS from reset, selects the MPHY reference clock frequency bit, and populates child nodes for the actual UFS controller.

## Important APIs/Data Structures
`struct ti_j721e_ufs` stores the mapped register base and the desired `TI_UFS_SS_CTRL` value. Important bits are `TI_UFS_SS_RST_N_PCS` and `TI_UFS_SS_CLK_26MHZ`. The driver uses `of_platform_populate()` and `of_platform_depopulate()` to manage child devices.

## Control Flow
Probe allocates state, maps resource 0, enables runtime PM, resumes the device, reads the unnamed MPHY clock rate, sets the 26 MHz selector if needed, asserts the reset-release bit, writes `TI_UFS_SS_CTRL`, stores driver data, and populates OF child devices. Remove depopulates children and disables runtime PM. Resume rewrites the cached control register so wrapper state is restored after system sleep.

## Dependencies
The driver depends on OF platform support, a memory resource for the wrapper registers, runtime PM, and an optional clock provider that reports the MPHY reference rate. It does not call UFSHCD directly.

## Integration Points
It is built by `CONFIG_SCSI_UFS_TI_J721E` and matches `ti,j721e-ufs`. Its main integration role is parent-device setup for a child UFS controller, commonly Cadence-based, described in device tree.

## Risks
Clock handling supports only a special 26 MHz bit; other rates are treated as default without validation. If child population fails, the code unwinds runtime PM but leaves any already-written wrapper state to hardware reset policy. Resume relies on `dev_set_drvdata()` having completed during probe.

## Test/Build Signals
Build with `SCSI_UFS_TI_J721E`. Runtime signals are successful register mapping, no `Cannot claim MPHY clock` error, correct child device creation, and resume rewriting `TI_UFS_SS_CTRL` without losing child-controller functionality.

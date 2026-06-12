# Research: sources/linux/arch/arm/mach-s3c/pm-common.c

## Purpose
helper functions to save and restore register state.

## Important APIs/Data Structures
- functions: s3c_pm_do_save, s3c_pm_do_restore, s3c_pm_do_restore_core

## Control Flow
The main callable path is organized around s3c_pm_do_save, s3c_pm_do_restore, s3c_pm_do_restore_core. Most state transitions are explicit MMIO read/modify/write sequences over controller registers rather than indirect helper APIs.

## Dependencies
- include dependencies: <linux/io.h>, <linux/kernel.h>, "pm-common.h"
- relies on Linux MMIO accessors and SoC virtual/physical address macros

## Integration Points
- integration is local: nearby machine files include or link this unit to complete board support

## Risks
- This translation unit touches low-level board or SoC state, so wrong register values, GPIO polarity, or callback ordering can break boot, suspend, or peripheral bring-up in ways that are hard to recover from remotely.
- Register save/restore order matters; mismatched sequencing can leave clocks, wake masks, or interrupt controllers in a partially restored state.

## Test/Build Signals
- Early failures usually show up as boot hangs, bad register reads, or peripheral probe errors because this code sits near MMIO setup.

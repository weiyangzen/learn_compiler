# Research: sources/linux/arch/arm/mach-davinci/pdata-quirks.c

## Purpose
This file exists to legacy platform_data quirks.

## Important APIs/Data Structures
Primary routines: `da850_vpif_legacy_register_capture`, `da850_vpif_capture_legacy_init_lcdk`, `da850_vpif_capture_legacy_init_evm`, `da850_vpif_display_legacy_init_evm`, `pdata_quirks_check`, `pdata_quirks_init`.
Named data structures: `pdata_init`.
Notable constants/macros: `TVP5147_CH0`, `TVP5147_CH1`, `TVP514X_STD_ALL`.

## Control Flow
Execution centers on routines such as `da850_vpif_legacy_register_capture`, `da850_vpif_capture_legacy_init_lcdk`, `da850_vpif_capture_legacy_init_evm`, `da850_vpif_display_legacy_init_evm`, `pdata_quirks_check`, and 1 more.. Ordering is driven by generic ARM init callbacks, board init, or subsystem registration rather than by a standalone loop.

## Dependencies
Direct code dependencies: `linux/kernel.h`, `linux/of.h`, `media/i2c/tvp514x.h`, `media/i2c/adv7343.h`, `common.h`, `da8xx.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-davinci` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `da850_vpif_legacy_register_capture`, `da850_vpif_capture_legacy_init_lcdk`, `da850_vpif_capture_legacy_init_evm`, `da850_vpif_display_legacy_init_evm`, `pdata_quirks_check`, `pdata_quirks_init` when those symbols are referenced from other files or callback tables.

## Risks
- The main risk is tight coupling to neighboring machine code and ARM platform conventions that are only loosely enforced by the type system.

## Test/Build Signals
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.

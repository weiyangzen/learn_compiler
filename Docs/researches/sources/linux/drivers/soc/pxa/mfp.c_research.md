# Research: sources/linux/drivers/soc/pxa/mfp.c

## Purpose
This file provides legacy PXA/MMP multi-function pin register configuration helpers for run mode and low-power mode.

## Important APIs/Data Structures
`struct mfp_pin` stores the original packed config, MFPR offset, run-mode register value, and low-power-mode register value for each pin in `mfp_table`. Public helpers include `mfp_config()`, `mfp_read()`, `mfp_write()`, `mfp_init_base()`, `mfp_init_addr()`, `mfp_config_lpm()`, and `mfp_config_run()`. Bit macros define alternate function, drive strength, edge detection, pulls, and sleep behavior.

## Control Flow
Platform init calls `mfp_init_base()` with the MMIO base and `mfp_init_addr()` with pin-to-offset maps. Board code or platform setup calls `mfp_config()` with packed pin configs; it decodes each entry, calculates run and low-power MFPR values, stores them in `mfp_table`, writes run-mode registers, and syncs with a readback. Suspend/resume-style paths can call `mfp_config_lpm()` and `mfp_config_run()` to program all configured pins.

## Dependencies
The file depends on raw MMIO access, spinlocks, and `linux/soc/pxa/mfp.h` encoding macros and limits. It is built for PXA3xx or MMP platforms via the Makefile.

## Integration Points
This is a board-support API rather than a device-tree pinctrl driver. Other PXA/MMP platform code supplies address maps and packed pin arrays, then uses the exported behavior to switch pin register state across runtime and low-power modes.

## Risks
Invalid pin numbers trigger `BUG_ON()`, so callers must validate packed configs. The code assumes `mfpr_mmio_base` and address maps are initialized before any read/write/config call. Pull settings can conflict with low-power bits, so the code computes separate run and LPM values when non-default pulls are requested.

## Test/Build Signals
Build under PXA3xx or MMP configs. Runtime validation should read back MFPR registers after `mfp_config()`, verify LPM/run transitions, test edge-clear behavior, and ensure address maps cover all pins used by board config.

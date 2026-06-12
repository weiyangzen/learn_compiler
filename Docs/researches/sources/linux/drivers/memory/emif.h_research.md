# Research: sources/linux/drivers/memory/emif.h

## Purpose
This header centralizes TI EMIF controller constants, register offsets, bit masks, timing defaults, PHY magic values, and SRAM PM interfaces shared by the EMIF driver and low-level assembly/SRAM code.

## Important APIs/Data Structures
The header defines EMIF register offsets such as `EMIF_SDRAM_CONFIG`, timing shadow registers, interrupt registers, ZQ/temperature configuration, DDR PHY controls, and external PHY shadow registers. It defines masks/shifts for each register field and policy constants such as low-power timeouts, ZQ intervals, and temperature alert defaults. `struct emif_regs` stores computed shadow register values for a frequency and includes unions for EMIF4D read-idle controls versus EMIF4D5 DLL calibration controls.

## Control Flow
There is no executable control flow. The header shapes how `emif.c` calculates and writes register values and how SRAM PM code saves/restores or enters/exits self-refresh.

## Dependencies
It is mostly self-contained, with C-only declarations hidden behind `#ifndef __ASSEMBLY__`. C users see extern symbols for `ti_emif_sram`, `ti_emif_pm_sram_data`, `ti_emif_regs_amx3`, and PM helper functions such as `ti_emif_save_context()` and `ti_emif_enter_sr()`.

## Integration Points
`emif.c` uses the register definitions heavily. Assembly and SRAM code use the shared layout constants and exported PM hooks. The `EMIF_SRAM_AM33_REG_LAYOUT` and `EMIF_SRAM_AM43_REG_LAYOUT` identifiers connect controller register layout to low-level save/restore code.

## Risks
Incorrect masks or shifts directly corrupt controller programming. The unioned fields in `struct emif_regs` require users to know whether the target is EMIF4D or EMIF4D5. Magic PHY constants are hardware-specific and should not be generalized without vendor documentation.

## Test/Build Signals
Build-time users validate that constants are visible in both C and assembly contexts. Runtime confidence comes indirectly through EMIF probe, DVFS/PM SRAM paths, temperature handling, and successful context save/restore on supported TI SoCs.

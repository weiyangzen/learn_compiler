# Research: sources/linux/drivers/memory/ti-emif-sram-pm.S

## Purpose
This ARM assembly file contains the low-level TI EMIF power-management routines that are copied into SRAM by `ti-emif-pm.c`. They save and restore EMIF register context, enter/exit SDRAM self-refresh, abort failed self-refresh, and rerun DDR3 hardware leveling during resume.

## Important APIs and Data Structures
- Entry symbols include `ti_emif_sram`, `ti_emif_save_context`, `ti_emif_restore_context`, `ti_emif_run_hw_leveling`, `ti_emif_enter_sr`, `ti_emif_exit_sr`, `ti_emif_abort_sr`, `ti_emif_pm_sram_data`, and `ti_emif_sram_sz`.
- The routines use offsets from `ti-emif-asm-offsets.h` into `struct ti_emif_pm_data` and saved EMIF register data.
- Register constants cover SDRAM config type, EMIF status-ready bit, power-management self-refresh fields, and AM43xx extended PHY register count.
- `ti_emif_pm_sram_data` reserves the SRAM data block used by all routines.

## Control Flow
`ti_emif_save_context()` reads EMIF timing, refresh, PM, ZQ, DDR PHY, QoS, OCP, and AM43xx extra PHY registers from the virtual EMIF base and stores them in SRAM data. `ti_emif_restore_context()` writes saved values back through the physical EMIF base, restoring timings, refresh, PM, QoS, OCP, optional AM43xx registers, ZQ config, and DDR2 SDRAM config ordering. `ti_emif_run_hw_leveling()` starts DDR3 read/write leveling and busy-waits for completion. `ti_emif_enter_sr()` sets self-refresh mode through the virtual base. `ti_emif_exit_sr()` toggles self-refresh mode through the physical base and waits for EMIF ready. `ti_emif_abort_sr()` clears self-refresh through the virtual base and waits for ready.

## Dependencies
- Includes Linux linkage macros, ARM assembler helpers, page definitions, local `emif.h`, and generated `ti-emif-asm-offsets.h`.
- Depends on being copied to SRAM because DDR may be unavailable during parts of suspend/resume.
- Depends on the C driver filling `ti_emif_pm_sram_data` with virtual/physical EMIF base addresses, saved-register storage, and layout selector.

## Integration Points
- `ti-emif-pm.c` copies this blob to SRAM and publishes function pointers into this code.
- Platform PM code calls these SRAM functions during suspend/resume transitions.
- AM335x and AM437x behavior is selected by the `EMIF_PM_CONFIG_OFFSET` layout value.
- The final `ti_emif_sram_sz` symbol lets the C driver know how many bytes to copy.

## Risks
- The code runs in fragile suspend/resume contexts where stack, MMU state, and DDR availability differ by entry point.
- Busy-wait loops have no timeout; hardware that never reports ready or leveling complete can hang resume.
- Generated offsets must match the C structures exactly.
- Register restore order is hardware-sensitive, especially DDR2 SDRAM config and AM43xx extended PHY registers.

## Test and Build Signals
- Build signal is successful ARM assembly with generated offsets available and linkage of exported symbols.
- Runtime signals are successful suspend/resume across EMIF context-loss states, DDR2/DDR3 memory-type coverage, and no L3/EMIF timeout failures after resume.
- Validation should compare saved/restored EMIF registers around low-power transitions.

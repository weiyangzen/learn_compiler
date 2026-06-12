# Research: sources/linux/include/video/s1d13xxxfb.h

## Purpose
This header defines the Epson S1D13xxx framebuffer driver's register map and platform-data contract. It covers chip identification, LCD/CRT timing registers, cursor registers, BitBLT registers, lookup-table registers, power-save registers, and initialization tables.

## Important APIs/Data Structures
`struct s1d13xxxfb_regval` stores an address/value pair for scripted register initialization, with special delay sentinel addresses `S1DREG_DELAYOFF` and `S1DREG_DELAYON`. `struct s1d13xxxfb_par` holds mapped registers, display state, product/revision IDs, a pseudo-palette, and optional suspend buffers. `struct s1d13xxxfb_pdata` supplies board-specific init register arrays and platform video power hooks. Key macros include product IDs, `S1D_PALETTE_SIZE`, and register offsets such as `S1DREG_LCD_DISP_*`, `S1DREG_CRT_DISP_*`, `S1DREG_BBLT_*`, and `S1DREG_LKUP_*`.

## Control Flow
Driver probe code reads `S1DREG_REV_CODE`, matches product/revision, maps registers into `s1d13xxxfb_par`, then walks `initregs` from platform data to program timing, memory, display, and power registers. Runtime framebuffer paths update palette entries, display start offsets, panning, cursor, or BitBLT registers. Suspend/resume flow optionally saves registers and display memory, calls platform hooks, and restores hardware state.

## Dependencies
The header assumes Linux types such as `u8`, `u16`, and `__iomem`, plus `CONFIG_PM` for optional fields. It does not include those headers itself, so including C files must already provide kernel type definitions.

## Integration Points
Board files or platform devices provide `s1d13xxxfb_pdata` to bind panel-specific register initialization and power sequencing to the generic framebuffer driver. The driver integrates with Linux fbdev through pseudo-palette storage and with platform power management through suspend/resume callbacks.

## Risks
Register values are board- and panel-specific; an incorrect `initregs` sequence can drive invalid timings or corrupt display memory. The header's comment notes that chip-specific definitions should be split if broader S1D13xxx support is added, so shared use across variants risks register drift. PM save buffers must match the actual register and framebuffer sizes to avoid incomplete restore.

## Test/Build Signals
Build signals include successful compilation with the board platform data and `CONFIG_PM` variants. Runtime signals include correct product ID detection, visible LCD/CRT output after init, palette correctness, BitBLT operations completing, and suspend/resume restoring the display without corruption.

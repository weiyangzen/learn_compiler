# Research: sources/linux/drivers/video/fbdev/via/hw.h

## Purpose
`hw.h` is the broad hardware programming contract for the VIA fbdev driver. It collects register programming constants, FIFO/fetch/power/scaling formulas, chip/function IDs, small register-layout structs, and prototypes for the low-level mode, output, color, and framebuffer helpers used by the driver implementation.

## Important APIs/Data Structures
Key structures include `io_register` for bitfield register loading, FIFO/fetch/start-address register descriptors, LCD power and scaling descriptor structs, `pll_limit`, `rgbLUT`, `IODATA`, `pci_device_id_info`, and `via_device_mapping`. It declares driver-wide APIs such as `var_to_timing()`, `viafb_set_vclock()`, `viafb_load_reg()`, `via_set_source()`, `via_set_state()`, `viafb_load_fetch_count_reg()`, `viafb_load_FIFO_reg()`, `viafb_setmode()`, `viafb_update_device_setting()`, and color-register setters.

## Control Flow
This header does not execute logic, but it shapes control flow by defining the formulas and register field maps consumed during mode setting, LCD scaling, FIFO programming, DPA tuning, and output routing. Implementations use these tables to translate abstract fbdev mode state into indexed sequencer/CRTC/graphics register writes.

## Dependencies
It includes `viamode.h`, `global.h`, and `via_modesetting.h`, and relies on Linux fbdev types such as `fb_var_screeninfo`, `fb_videomode`, and `seq_file`.

## Integration Points
The file is central to `lcd.c`, `viafbdev.c`, `vt1636.c`, `viamode.c`, and low-level hardware code outside this subset. It also bridges user-facing configuration state (`viafb_*` externs) to register programming helpers.

## Risks
Most constants are hardware magic values; incorrect edits can silently break display timing, FIFO thresholds, LCD power sequencing, or output skew on specific chip generations. The header exposes many global variables and APIs, so compile coupling is high.

## Test/Build Signals
Build failures would usually appear as missing prototypes, incomplete struct definitions, or enum/constant mismatches. Runtime validation needs hardware smoke tests across CRT, DVI, LVDS, single/dual-head, panel scaling, and suspend/resume paths.

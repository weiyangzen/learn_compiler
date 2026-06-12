# Research: sources/linux/drivers/video/fbdev/via/dvi.c

## Purpose
`dvi.c` implements DVI/TMDS transmitter identification, connector sensing, EDID-derived limit discovery, DVI mode timing selection, and DVI output enable/disable programming for the VIA framebuffer driver.

## Important APIs/data structures
Exported functions are `viafb_init_dvi_size()`, `viafb_tmds_trasmitter_identify()`, `viafb_dvi_set_mode()`, `viafb_dvi_sense()`, `viafb_dvi_disable()`, and `viafb_dvi_enable()`. Static helpers wrap TMDS I2C register reads/writes, query EDID, parse monitor descriptor blocks for max pixel clock, and patch DVP skew settings.

The implementation relies heavily on global `viaparinfo`, its `chip_info->tmds_chip_info`, shared `tmds_setting_info`, output-interface constants, and chip IDs from `chip.h`.

## Control flow
TMDS identification temporarily powers relevant pads, probes for a VT1632 transmitter on VIA I2C ports 31 and 2C, programs VT1632 register `0x08` when found, otherwise marks integrated TMDS on specific CX700 layouts or restores pad registers and reports no transmitter. DVI size initialization senses the connector and, when EDID version 1 is detected, scans descriptor blocks for range limits to fill `max_pixel_clock`.

DVI sense powers pads/control bits, reads TMDS status register `0x09`, falls back to EDID presence, and restores saved registers. Mode setting copies the fb var and, if the requested clock exceeds the TMDS setting maximum, substitutes a reduced-blanking 60 Hz mode before calling `viafb_fill_crtc_timing()`. Enable/disable writes chip- and interface-specific CR/SR/TMDS registers and applies DVP skew patches.

## Dependencies
The file depends on VIA I2C helpers, VIA register access helpers, chip/output global state from `global.h`, mode helpers such as `viafb_get_best_rb_mode()` and `viafb_fill_var_timing_info()`, and DVI constants from `dvi.h`.

## Integration points
`hw.c` calls TMDS identification and DVI size setup during chip initialization and calls `viafb_dvi_set_mode()`, `viafb_dvi_enable()`, and `viafb_dvi_disable()` during modeset transitions. Connector sense and EDID data influence the mode timing limits used by the display pipeline.

## Risks
The code mutates global transmitter target address while querying EDID and must restore it correctly; `viafb_dvi_query_EDID()` restores only on the success path, leaving a potential target-address leak on failure. `viafb_dvi_sense()` contains a duplicated `if (gfx_chip_name == UNICHROME_CLE266)` line. EDID parsing is minimal and only reads range descriptors for max pixel clock. Many paths assume `viaparinfo` and nested pointers are valid globals. Hardware pad toggling must be exact to avoid disrupting other outputs.

## Test/build signals
Build coverage requires VIA fbdev with VIA I2C helpers. Runtime signals include VT1632 or integrated TMDS identification, successful DVI sense via status or EDID, correct max pixel clock reporting from EDID range descriptors, fallback to reduced blanking when needed, and visible DVI output after `viafb_dvi_enable()` for DVP0/DVP1/DFP/TMDS interface variants.

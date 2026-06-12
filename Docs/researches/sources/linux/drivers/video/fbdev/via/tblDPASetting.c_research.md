# Research: sources/linux/drivers/video/fbdev/via/tblDPASetting.c

## Purpose
`tblDPASetting.c` provides static Digital Phase Adjustment / driving-strength tables used to tune VIA graphics output pads for different pixel clock ranges and chip families.

## Important APIs/Data Structures
It defines `GFX_DPA_SETTING_TBL_VT3324`, `GFX_DPA_SETTING_TBL_VT3327`, and `GFX_DPA_SETTING_TBL_VT3364`. Each row is a `struct GFX_DPA_SETTING` keyed by a `DPA_CLK_RANGE_*` value and carrying DVP0, DVP1, DFP-high, and DFP-low skew/driving values.

## Control Flow
The file is data-only. `vt1636.c` selects a row by converting LVDS pixel clock to a DPA range and passes the selected row into `viafb_set_dpa_gfx()`.

## Dependencies
It includes `global.h`, which supplies `struct GFX_DPA_SETTING` and register-related constants. Range enum values come from `tblDPASetting.h`.

## Integration Points
The VT1636 skew patch functions use these tables for VT3324, VT3327, and VT3364 graphics chips. Procfs direct DPA controls in `viafbdev.c` expose some of the same underlying registers for manual inspection or override.

## Risks
Values are undocumented hardware tuning constants; changing a single cell can cause signal-integrity problems on specific boards, resolutions, or output interfaces. Comments contain apparent typo ranges for 100-150 MHz and >150 MHz, so code should rely on enum/range logic rather than comment text.

## Test/Build Signals
Build requires `GFX_DPA_SETTING` to match initializer width. Runtime validation requires high/low pixel-clock LVDS/DVI modes on affected chipsets and checking for stable display without flicker or corruption.

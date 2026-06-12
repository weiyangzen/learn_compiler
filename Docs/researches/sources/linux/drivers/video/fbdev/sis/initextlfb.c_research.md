# Research: sources/linux/drivers/video/fbdev/sis/initextlfb.c

## Purpose
This source provides Linux framebuffer-specific helper routines layered on top of the shared SiS initialization tables. It converts a SiS mode number and refresh-rate index into framebuffer pixel clock data, detailed timing margins/syncs, and total horizontal/vertical dimensions.

## Important APIs and Data Structures
`sisfb_mode_rate_to_dclock()` returns the pixel clock in Hz-like units derived from `SiS_VCLKData[ClockIndex].CLOCK * 1000`, falling back to `65000` when initialization or mode lookup fails. `sisfb_mode_rate_to_ddata()` fills a `struct fb_var_screeninfo` using CRT1 timing-table data and sync/interlace flags. `sisfb_gettotalfrommode()` extracts total horizontal and vertical sizes from the CRT1 CRTC table.

The implementation relies on `struct SiS_Private` tables including `SiS_EModeIDTable`, `SiS_RefIndex`, `SiS_VCLKData`, `SiS_CRT1Table`, and `SiS_UseWide`. It calls `SiSInitPtr()`, `SiS_SearchModeID()`, and `SiS_Generic_ConvertCRData()`.

## Control Flow
Each public helper initializes SiS table pointers, normalizes `rateindex` from one-based to zero-based when nonzero, and maps special 315-family mode aliases `0x5a` to `0x50` and `0x5b` to `0x56`. It then searches the mode table, obtains the reference-rate table index, and chooses either normal timing or wide timing depending on `HaveWideTiming` and `SiS_UseWide`.

For detailed data, CRTC bytes are converted into `fb_var_screeninfo`, sync polarities are derived from `Ext_InfoFlag`, and `vmode` is set to interlaced, double-scan, or non-interlaced. For totals, register bitfields from `CR[14]`, `CR[0]`, `CR[13]`, `CR[6]`, and `CR[7]` are assembled into totals and vertical total is doubled for interlace.

## Dependencies
The file depends on `initdef.h`, `vgatypes.h`, `vstruct.h`, Linux framebuffer types, and the shared SiS initialization implementation that owns the mode, reference, VCLK, and CRTC tables. `CONFIG_FB_SIS_315` enables the special mode alias handling.

## Integration Points
The functions are declared in `sis.h` for use by the main fbdev mode-setting path. They bridge SiS BIOS-style mode tables into Linux fbdev `fb_var_screeninfo` timing fields and mode totals, which are needed for mode validation, refresh reporting, and current mode bookkeeping.

## Risks
Invalid or out-of-range refresh indices are only normalized and then added to the reference index; the code assumes the caller passes a valid rate for the selected mode. Wide modes ignore `rateindex`, which is intentional but can surprise callers expecting refresh-specific results. The fallback clock value of `65000` can mask lookup failure if the caller does not treat error paths separately. The CRTC bitfield extraction is table-format dependent.

## Test and Build Signals
Build coverage requires the SiS fbdev driver and both mode-table providers. Runtime signals include correct pixel clock reporting, sane `fb_var_screeninfo` margins and sync flags, correct interlace/double-scan mode flags, and correct total dimensions for standard, wide, and 315-family alias modes.

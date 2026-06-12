# Research: sources/linux/drivers/video/fbdev/sis/310vtbl.h

## Purpose
`310vtbl.h` is the static register and mode table header for SiS 315/330/340-series framebuffer initialization. It provides the 310-family counterpart to the 300-series tables, covering extended mode IDs, reference timings, CRT1 register programming, memory clocks for multiple chip revisions, panel delays, LCD bridge data, LVDS/TV data, Chrontel TV encoder registers, and TV VCLK choices.

## Important APIs/data structures
The file exports static constant tables such as `SiS310_EModeIDTable`, `SiS310_RefIndex`, `SiS310_CRT1Table`, several `SiS310_MCLKData_*` variants for 315, 650, 330, 660, 760, 761, and 340-era parts, `SiS310_SR15`, `SiS310_PanelDelayTbl`, `SiS310_PanelDelayTblLVDS`, LCD data tables for 1024x768 and 1280x1024 panels, `SiS310_CRT2Part2_1024x768_1`, Chrontel TV LVDS/CRT1/register tables, and `SiS310_CHTVVCLK*` byte arrays. It relies on structure types such as `struct SiS_Ext`, `struct SiS_Ext2`, `struct SiS_CRT1Table`, `struct SiS_MCLKData`, `struct SiS_LCDData`, `struct SiS_LVDSData`, and `struct SiS_CHTVRegData`.

## Control flow
This header has no functions. The consuming SiS initialization code selects rows based on requested mode, resolution, refresh, output target, panel family, chip variant, and TV standard. Mode and reference-index tables are scanned until sentinel entries, while fixed-size byte arrays are indexed by the caller's TV or timing mode selection.

## Dependencies
The header depends on SiS init-code definitions for the table structures and constants such as `SIS_RI_*`. The many `MCLKData` variants imply caller-side chip detection and table selection. Chrontel and LVDS tables depend on the bridge/TV handling code understanding the encoded register sequences.

## Integration points
The file is consumed by the SiS framebuffer driver's initialization objects built into `sisfb.o`. It integrates with mode validation and programming for the 310-family path and complements `300vtbl.h`, which serves older hardware. The table values feed CRT1, CRT2, LCD, LVDS, TV, and memory clock programming rather than exposing any public API.

## Risks
The main risk is table skew: row widths must stay exactly aligned with structure definitions, chip-specific tables must match caller expectations, and sentinels must remain intact for scan-based lookups. Because values are hardware register constants, small edits can cause output-specific regressions that normal compile tests cannot detect. The 310 header also has broader chip coverage than the 300 header, so one table change can affect only a narrow subset of SiS variants.

## Test/build signals
Build validation comes from compiling `CONFIG_FB_SIS` with all table initializers accepted by the current structure layouts. Runtime validation needs 315/330/340-family hardware paths and should exercise standard CRT modes, wide modes, LVDS panels, and Chrontel TV standards. Negative signals include incorrect mode lookup, bad refresh timings, broken memory-clock setup, blank CRT2/LVDS/TV outputs, or unresolved data references in the SiS init code.

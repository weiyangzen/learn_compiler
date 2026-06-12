# Research: sources/linux/drivers/video/fbdev/sis/300vtbl.h

## Purpose
`300vtbl.h` is a static data table header for the SiS 300-series framebuffer initialization code. It supplies mode IDs, reference timing indexes, CRT1 register sets, memory-clock settings, panel delays, LCD bridge data, LVDS descriptors, Chrontel TV encoder data, and TV clock lookup arrays for older SiS 300-family hardware.

## Important APIs/data structures
The file defines constant tables rather than functions. Major tables include `SiS300_EModeIDTable`, `SiS300_RefIndex`, `SiS300_VBModeIDTable`, `SiS300_CRT1Table`, `SiS300_MCLKData_630`, `SiS300_MCLKData_300`, `SiS300_SR15`, `SiS300_PanelDelayTbl`, LCD data tables for 1024x768 and 1280x1024 panels, `SiS300_CRT2Part2_1024x768_*`, BARCO and 848x480 LVDS tables, `SiS300_PanelType04_*` descriptors, Chrontel TV CRT1/register tables, and `SiS300_CHTVVCLK*` arrays. The element types such as `struct SiS_Ext`, `struct SiS_Ext2`, `struct SiS_CRT1Table`, and `struct SiS_MCLKData` are provided by the SiS initialization code that includes this header.

## Control flow
There is no executable control flow in this header. Runtime control flow comes from SiS mode-setting code walking the tables by mode ID, reference index, panel type, bridge type, TV standard, or chip family, then using the selected rows to program sequencer, CRT, bridge, memory-clock, LCD, LVDS, or TV encoder registers. Several tables use sentinel rows such as mode ID `0xff` or marker values like `0xffff` to terminate scans.

## Dependencies
The header depends on SiS driver type definitions, mode index constants such as `SIS_RI_*`, and the consuming initialization logic in the SiS fbdev driver. It is intentionally included as C data, so its static declarations rely on the includer providing all structure layouts and symbolic constants.

## Integration points
The data integrates with the `sisfb` driver built by the sibling Makefile. It is specific to the 300-series path, complementing the 310-series table header. Mode selection, CRT1 timing programming, video bridge setup, LCD panel handling, and TV encoder setup all depend on these table values being consistent with the hardware programming sequences in the SiS init code.

## Risks
The data is hardware magic-number heavy, and many values encode register-level behavior with limited local explanation. Incorrect table edits can break only specific resolutions, refresh rates, panel types, bridge chips, or TV standards, making regressions hard to catch without real hardware. Sentinel integrity matters because consumers likely scan until terminators. The licensing header contains dual license text that should be preserved during edits.

## Test/build signals
Build success requires the table row initializers to match the structure definitions used by the SiS init code. Runtime validation requires SiS 300-series hardware or emulation exercising mode switches across CRT, LCD/LVDS, and TV outputs. Useful negative signals are failed mode selection, corrupted timings, blank displays, or unresolved references when `CONFIG_FB_SIS` builds `sisfb`.

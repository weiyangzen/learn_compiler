# Research: sources/linux/drivers/video/fbdev/sis/sis_main.h

## Purpose
`sis_main.h` is the data-heavy companion header for `sis_main.c`. It defines driver defaults, boot/module parameter backing variables, supported PCI device metadata, the global card/heap anchors, the SiS BIOS mode table, panel/type/refresh/DDC lookup tables, Chrontel special-case data, and custom timing identification records used during probe and mode selection.

## Important APIs and Data Structures
- `my_default_var` is the fbdev default `struct fb_var_screeninfo` template copied into each device and later filled with the selected mode.
- Static `sisfb_*` variables hold boot/module options before a PCI device exists: memory split, acceleration, y-panning, ROM/OEM policy, requested mode/rate, CRT1/CRT2 overrides, PDC/PDCA, LCD scaling, special timing, panel mode flags, TV standard/plug, and TV offsets.
- `struct sisfb_chip_info` maps each supported logical chip to a VGA engine family, mode-number index, hardware cursor allocation size, CRT2 write-enable register bit, and user-visible chip name.
- `sisfb_pci_table` maps PCI vendor/device IDs to `sisfb_chip_info` entries through `driver_data`; it is exported with `MODULE_DEVICE_TABLE()`.
- `card_list` tracks probed cards, while `sisfb_heap` preserves a first-card global heap pointer for old DRM behavior.
- `struct _sisbios_mode` and `sisbios_mode[]` are the central mode catalog. Each entry carries a string name, SiS 300/315 mode numbers, SiS-defined and real VESA IDs, resolution, bpp, default refresh index, text geometry, and chipset applicability.
- `sis_lcd_data[]`, `sis300paneltype[]`, `sis310paneltype[]`, and `sis661paneltype[]` translate panel IDs into LCD type constants, native resolutions, and default mode indices.
- `sis_crt2type[]` and `sis_tvtype[]` translate user option strings into CRT2 output, TV plug, and TV-standard flag values.
- `sisfb_vrate[]` maps resolution/refresh choices to SiS refresh indices.
- `sisfb_ddcsmodes[]` and `sisfb_ddcfmodes[]` support EDID established/standard timing fallback range calculation.
- `mychswtable[]` and `mycustomttable[]` identify board-specific GPIO/timing quirks using subsystem IDs, ROM version/date/checksum/footprints, and named special timing options.

## Control Flow
- Before hardware probing, built-in or module parameter parsing writes to the static `sisfb_*` variables declared here.
- During `sisfb_probe()`, `sisfb_chip_info` and `sisfb_pci_table` choose the logical chip entry and copy relevant defaults into the per-card `struct sis_video_info`.
- Mode parsing and validation scan `sisbios_mode[]` by name, VESA ID, resolution, depth, chipset mask, and mode-number index.
- LCD detection reads hardware panel IDs and indexes the panel translation arrays, then searches `sis_lcd_data[]` for native dimensions and default mode selection.
- CRT2 and TV option parsing scan `sis_crt2type[]` and `sis_tvtype[]` before hardware exists, then later compatibility checks in `sis_main.c` apply those choices to actual bridge capabilities.
- EDID handling in `sis_main.c` uses the DDC timing tables here when the EDID lacks a monitor range descriptor.
- Custom timing detection scans `mycustomttable[]`, comparing the current chip, ROM data, subsystem IDs, and optional footprint bytes to select a `CUT_*` special timing value.

## Dependencies
- Includes `vstruct.h` for `CUT_*` special timing constants and shared mode-setting structures.
- Includes `sis.h` for chip IDs, PCI IDs, bridge/output flags, LCD type constants, hardware cursor sizes, CRT2 write-enable constants, and other driver constants.
- Depends on fbdev types and constants through `struct fb_var_screeninfo` and `FB_ACTIVATE_NOW`/`FB_VMODE_NONINTERLACED`, made available through the includer chain in this driver.
- The PCI ID table depends on Linux PCI device ID constants and `MODULE_DEVICE_TABLE()`.

## Integration Points
- `sis_main.c` includes this header directly and uses its static variables and tables as same-translation-unit state.
- The PCI core consumes `sisfb_pci_table` through the `pci_driver` defined in `sis_main.c`.
- Mode setup integrates `sisbios_mode[]` with backend calls that expect SiS mode numbers and refresh indices.
- LCD, TV, CRT2, DDC, and custom timing tables feed detection and fallback logic in `sis_main.c`.
- Module/built-in option strings are intentionally coupled to table spellings such as mode names, CRT2 type names, TV standard names, and custom timing `optionName` values.

## Risks
- This header defines static storage, not just declarations; including it from more than one C file would create separate copies of driver state and tables.
- Table indices are semantic. Constants such as `DEFAULT_MODE`, `MODE_FSTN_8`, `DEFAULT_MODE_848`, and LCD default indices assume the current `sisbios_mode[]` ordering.
- The `mode_no[2]` array relies on `mni` from `sisfb_chip_info` to select the SiS 300 versus SiS 315 backend mode number; a wrong index would program the wrong hardware mode.
- Some 24 bpp user-facing names map to 32 bpp framebuffer depth, which is intentional but easy to misinterpret.
- Custom timing records encode vendor-specific ROM signatures and subsystem IDs; stale or overly broad entries can apply special timings to the wrong hardware.
- Parameter backing variables are global until copied into each card; multi-card systems share the same requested defaults unless later per-card state diverges.

## Test/Build Signals
- Compile coverage depends on `CONFIG_FB_SIS_300`, `CONFIG_FB_SIS_315`, `MODULE`, and architecture guards; the PCI ID table and several option variables change shape under these flags.
- Successful integration is visible at runtime when probe logs the selected chip name, default mode, detected LCD dimensions, bridge type, TV output, and custom timing selection.
- Mode-table health is indirectly tested by parameter parsing, fbdev `check_var`, and default mode selection. Broken sentinel entries or default indices would cause failed mode lookup or validation.
- No self-tests exist in this header. Useful validation is a kernel build with both SiS families enabled plus boot/module tests for representative mode strings, VESA IDs, CRT2 options, TV standards, and custom timing overrides.

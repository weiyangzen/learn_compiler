# Research: sources/linux/drivers/gpu/drm/ast/ast_tables.h

## Purpose
`ast_tables.h` stores standard VGA/VESA programming tables used by the AST VBIOS-style modesetting path. It is data-only and represents baseline text, EGA, VGA, high-color, and true-color register presets.

## Important APIs/Data Structures
The central object is `static const struct ast_vbios_stdtable vbios_stdtable[]`. Index macros `TextModeIndex`, `EGAModeIndex`, `VGAModeIndex`, `HiCModeIndex`, and `TrueCModeIndex` name entries. Each table entry contains sequencer, CRTC, attribute, graphics, and miscellaneous values through `struct ast_vbios_stdtable` from `ast_drv.h`.

## Control Flow
There is no executable control flow. Consumers index `vbios_stdtable` by mode class and write the embedded register arrays to VGA-compatible hardware.

## Dependencies
The header includes `ast_drv.h` for `struct ast_vbios_stdtable`. It is otherwise self-contained static data ported from the xf86-video-ast driver.

## Integration Points
AST mode initialization code uses these tables alongside enhanced VBIOS mode timings from `ast_vbios.c`. The table indexes must stay aligned with callers that select mode classes.

## Risks
Register arrays contain sentinel-like `0xff` values and fixed ordering; malformed data can program wrong VGA registers. Because the table is static in a header, including it in multiple C files would duplicate storage unless the include discipline remains narrow.

## Test/Build Signals
Compile checks require the structure layout from `ast_drv.h`. Runtime signals are correct legacy VGA/text-mode restoration, valid CRTC timing setup, and no visible corruption when switching between standard mode classes.

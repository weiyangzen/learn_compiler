# Research: sources/linux/drivers/gpu/drm/ast/ast_vbios.h

## Purpose
`ast_vbios.h` defines the AST enhanced VBIOS timing record format, timing flag bits, DCLK indexes, and the lookup API used to translate DRM modes into AST register programming data.

## Important APIs/Data Structures
`struct ast_vbios_enhtable` stores horizontal/vertical totals, display sizes, front porches, sync widths, clock index, flags, refresh metadata, and mode ID. Flag macros encode character clocking, borders, widescreen/new-mode hints, sync polarities, line compare, and `AST2500PreCatchCRT`. `ast_vbios_mode_is_valid()` tests nonzero totals and refresh.

## Control Flow
The header has one inline validity check. Data-table consumers iterate until `AST_VBIOS_INVALID_MODE`, whose zeroed fields make `ast_vbios_mode_is_valid()` false.

## Dependencies
It includes Linux types and forward-declares `struct ast_device` and `struct drm_display_mode`.

## Integration Points
`ast_vbios.c` fills arrays of this structure, while AST CRTC programming uses `dclk_index`, timing fields, and flags to program hardware. The public `ast_vbios_find_mode()` is the integration boundary from DRM mode validation/setup into AST timing tables.

## Risks
DCLK index constants are hardware-table ABI; renumbering or mismatching them breaks pixel-clock programming. The invalid sentinel depends on zero not being a valid timing field.

## Test/Build Signals
Compile coverage ensures users include the correct declaration. Runtime signals include correct clock selection for each VBIOS mode and proper rejection of unsupported/invalid table entries.

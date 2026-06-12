# Research: sources/linux/drivers/gpu/drm/ast/ast_cursor.c

## Purpose
`ast_cursor.c` implements the AST hardware cursor plane, including VRAM placement, image conversion, hardware signature writes, position programming, and atomic plane callbacks.

## Important APIs/Data Structures
- Cursor limits are 64x64 pixels with 16-bit ARGB4444 hardware storage plus a 32-byte signature.
- `ast_cursor_vram_offset()` places the cursor buffer at the end of usable VRAM with 8-byte alignment.
- `ast_cursor_plane_formats[]` supports ARGB4444 and ARGB8888.
- `ast_cursor_plane_init()` creates a DRM cursor plane with shadow-plane helpers and damage clips.

## Control Flow
Atomic check rejects scaling and cursor images larger than 64x64. Atomic update converts or copies the framebuffer to ARGB4444, writes image/checksum/signature to VRAM, programs cursor base, updates signature coordinates, computes negative-position offsets, and enables the cursor. Disable clears the hardware cursor enable bit.

## Dependencies
It depends on DRM shadow-plane, damage, format conversion, GEM framebuffer CPU access, AST VRAM mapping from `ast_mm.c`, and VGA indexed register helpers.

## Integration Points
`ast_mode_config_init()` initializes this cursor plane and attaches it to the AST CRTC. `ast_mode.c` reserves primary framebuffer space below the cursor allocation.

## Risks
Cursor VRAM allocation fails if usable VRAM is too small. CPU access failure falls back to an all-white square, which is visible behavior. Endianness-specific copying must match hardware format.

## Test/Build Signals
Test cursor creation, ARGB8888-to-ARGB4444 conversion, negative cursor positions, disable during full modesets, and operation on small VRAM sizes.

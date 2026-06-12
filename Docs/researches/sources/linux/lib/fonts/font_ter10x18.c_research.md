# Research: sources/linux/lib/fonts/font_ter10x18.c

## Purpose

`sources/linux/lib/fonts/font_ter10x18.c` provides the built-in `TER10x18` console font as a static bitmap asset. It defines a 256-character glyph table for a 10-pixel-wide, 18-pixel-high font and publishes the `font_ter_10x18` descriptor used by the shared Linux console font infrastructure.

The file is almost entirely data: annotated hexadecimal rows describe each glyph, and the descriptor connects that data to the common font metadata contract.

## Important APIs/Data Structures

- `FONTDATAMAX` is defined as `9216`, matching `256 chars * 18 rows * 2 bytes per row` for a 10x18 font stored in 16-bit row slots.
- `static const struct font_data fontdata_ter10x18` stores `{ 0, 0, FONTDATAMAX, 0 }` plus the raw glyph bytes.
- `const struct font_desc font_ter_10x18` is the public descriptor:
  - `.idx = TER10x18_IDX`
  - `.name = "TER10x18"`
  - `.width = 10`
  - `.height = 18`
  - `.charcount = 256`
  - `.data = fontdata_ter10x18.data`
  - `.pref = 5` on `__sparc__`, otherwise `-1`
- The file includes `<linux/module.h>` and `"font.h"`. The descriptor itself does not declare module metadata in this file.

Each glyph has 18 scanlines. Each scanline is stored as two bytes, with comments showing a 10-character visual mask such as `##########` or `----------`. The two-byte storage leaves unused padding bits outside the visible 10-pixel width.

## Control Flow

There is no runtime control flow. The compiler emits the bitmap data and descriptor as constants. Consumers select the descriptor elsewhere and compute glyph offsets from the metadata:

`glyph_offset = character_index * height * bytes_per_row`

For this file, the effective row stride is two bytes because a 10-pixel-wide row cannot fit in one byte.

The only branch is compile-time:

- `__sparc__` builds set `.pref = 5`.
- Other builds set `.pref = -1`.

## Dependencies

- `"font.h"` supplies `struct font_data`, `struct font_desc`, and `TER10x18_IDX`.
- `<linux/module.h>` is included but no module macros or exported symbols appear in this file.
- Rendering code must interpret the descriptor and packed glyph rows consistently with the shared font subsystem.
- No dynamic memory, device APIs, locks, or helper functions are used by this source file.

## Integration Points

The integration point is the `font_ter_10x18` descriptor. Font registry and console rendering code can use it to identify `TER10x18`, inspect dimensions, and read the glyph byte table.

Important integration contracts:

- `FONTDATAMAX` must stay consistent with `charcount`, `height`, and the two-byte row stride.
- `.width = 10` tells renderers only the first 10 bits of each two-byte row are visible.
- `.data` points into the embedded `fontdata_ter10x18.data` table; the backing table is `static const` and must outlive all users.
- `.idx = TER10x18_IDX` must remain aligned with the shared font index definitions.
- `.pref` participates in architecture-specific default font ranking.

## Risks

- The table is large, so a single missing byte can shift subsequent rows or glyphs while still producing compilable C.
- Width and storage stride differ: the visible width is 10 pixels, but each row consumes 16 bits. Consumers or maintenance scripts that assume one byte per row would compute bad offsets.
- `FONTDATAMAX` must remain `9216`; changing dimensions or character count requires a complete data regeneration.
- Comments show glyph shapes but are not validated against byte values, so comments can drift from data.
- The `<linux/module.h>` include may look unused in this isolated file, but removing includes in kernel-style source can have build-environment side effects and should be validated through the kernel build.
- The SPARC `.pref = 5` behavior affects default selection ordering.

## Test/Build Signals

- A successful C build verifies the static initializer, include availability, and descriptor symbol type.
- A data-size sanity check should confirm `9216 == 256 * 18 * 2`.
- Visual console testing should select `TER10x18` and check that glyphs render at 10x18 without horizontal bit shifts, row truncation, or character-index drift.
- Cross-architecture coverage should include a normal build using `.pref = -1` and, where applicable, a SPARC build using `.pref = 5`.

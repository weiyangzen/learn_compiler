# Research: sources/linux/lib/fonts/fonts.c

## Purpose

This file implements common console font data management and lookup. It imports user-provided fonts into the kernel's packed glyph format, reference-counts dynamically allocated font buffers, exports font data back to user layout, and chooses named or default built-in fonts from the configured font list.

## Important APIs/Data Structures

- `font_data_import()` allocates a `struct font_data`, copies glyph rows from a `struct console_font`, stores size/checksum metadata, and returns `font_data_t *`.
- `font_data_get()` and `font_data_put()` maintain references for imported fonts while treating built-in fonts as static read-only buffers.
- `font_data_size()`, `font_data_is_equal()`, and `font_data_export()` expose size, comparison, and user-layout export behavior.
- `fonts[]` is a compile-time array of `const struct font_desc *` guarded by many `CONFIG_FONT_*` options.
- `find_font()` performs name lookup, and `get_default_font()` scores configured fonts against resolution, supported width/height masks, and architecture-specific preferences.
- Metadata access macros `REFCOUNT(fd)`, `FNTSIZE(fd)`, and `FNTSUM(fd)` read words stored immediately before `font_data_t` data.

## Control Flow

Font import validates multiplication and allocation-size overflow, allocates one buffer, zeroes metadata, copies each glyph from the source pitch into the kernel pitch, optionally computes a checksum, and initializes metadata. Reference helpers branch on whether the refcount metadata is zero, which marks internal fonts. Export validates empty font fields as a no-op, checks requested output size against stored font size, copies each glyph, and clears trailing pitch padding. Lookup iterates the configured `fonts[]` array. Default selection scores every font, adjusting for low vertical resolution, high-resolution density, caller-supported dimensions, and m68k platform preferences.

## Dependencies

- Uses kernel allocation, string, overflow, and bit helpers from `<linux/slab.h>`, `<linux/string.h>`, `<linux/overflow.h>`, and related headers.
- Depends on `<linux/kd.h>` for `struct console_font`.
- Depends on local `"font.h"` for `struct font_data`, `font_data_t`, descriptor declarations, index constants, and glyph pitch helpers.
- Has optional m68k setup dependencies through `<asm/setup.h>` and `MACH_IS_*` checks.

## Integration Points

- Built-in font descriptor files, including `font_ter16x32.c`, feed the `fonts[]` registry.
- Console and framebuffer code use exported symbols to import, compare, retain, release, export, find, and choose fonts.
- The optional checksum callback lets fbcon pass a checksum implementation such as CRC32 without making this file own that algorithm.

## Risks

- Metadata is stored in negative indices relative to `font_data_t *`; callers must only pass buffers created by this subsystem or built-in font data with the same layout.
- Reference counting is not atomic in this file, so external synchronization is required if imported font buffers are shared across concurrent mutation paths.
- `font_data_export()` computes `font->charcount * glyphsize` without the same explicit overflow helper used by import; the inputs are expected to be bounded by console font validation.
- `font_data_is_equal()` intentionally refuses equality between internal and imported fonts to preserve lifetime semantics; callers expecting byte-only equality may be surprised.

## Test/Build Signals

- `BUILD_BUG_ON(!num_fonts)` catches builds with no configured fonts unless `NO_FONTS` has already produced an error.
- Exported symbols provide link-time signals for console/font users.
- Runtime signals include successful font import/export round trips, reference release behavior, `find_font()` by name, and `get_default_font()` selecting a descriptor for supported geometry masks.

# Research: sources/linux/lib/fonts/font_acorn_8x8.c

## Purpose

`font_acorn_8x8.c` supplies an Acorn-like 8-by-8 bitmap font with PC graphics characters. It defines 256 glyphs, 8 bytes per glyph, for a 2048-byte bitmap payload.

The file differs from the generated VGA files in formatting and intent: it carries compact one-line glyph initializers and includes many repeated placeholder-like block patterns for unsupported or undefined entries, while still exposing the same descriptor shape.

## Important APIs/Data Structures

- `FONTDATAMAX` is `2048`, matching `256 * 8`.
- `static const struct font_data acorndata_8x8` owns the raw glyph bytes.
- `const struct font_desc font_acorn_8x8` publishes the font:
  - `.idx = ACORN8x8_IDX`
  - `.name = "Acorn8x8"`
  - `.width = 8`
  - `.height = 8`
  - `.charcount = 256`
  - `.data = acorndata_8x8.data`
  - `.pref = 20` when `CONFIG_ARCH_ACORN` is defined, otherwise `.pref = 0`

## Control Flow

This file has no functions and no runtime control flow. Its only conditional behavior is compile-time selection of the descriptor preference value through `#ifdef CONFIG_ARCH_ACORN`.

Glyph lookup follows the same flat layout as the other 8-by-8 fonts: character `c` starts at `acorndata_8x8.data + c * 8`, and the next 8 bytes are top-to-bottom scanlines.

## Dependencies

- Includes `"font.h"` for `struct font_data`, `struct font_desc`, and `ACORN8x8_IDX`.
- Uses the `CONFIG_ARCH_ACORN` preprocessor symbol to raise the font preference on Acorn builds.
- Depends on consumers respecting the descriptor dimensions and reading one byte per row.

## Integration Points

The exported interface inside the compilation unit is the `font_acorn_8x8` descriptor. Font selection code can use `.idx`, `.name`, and `.pref` to choose it. The conditional preference is the main integration detail: on Acorn-configured builds this font advertises itself as a better default candidate than it does on non-Acorn builds.

The data table includes PC graphics character coverage, so it integrates with text console paths that rely on line-drawing and block glyphs in the extended character range.

## Risks

- The `CONFIG_ARCH_ACORN` preference changes font selection behavior at compile time. A configuration mismatch could choose a less appropriate default font.
- Some glyph slots intentionally repeat simple block patterns. That may be correct for this font, but it can look like accidental duplication during review.
- The compact initializer format has fewer per-row comments than the generated VGA files, so byte-level visual review is harder.
- As with the other flat tables, any missing or extra byte shifts later glyphs and corrupts character mapping.

## Test/Build Signals

- Size invariant: `FONTDATAMAX == 2048 == 256 * 8`.
- Descriptor invariant: `.width == 8`, `.height == 8`, and `.charcount == 256`.
- Build coverage should include both `CONFIG_ARCH_ACORN` and non-`CONFIG_ARCH_ACORN` preprocessing paths if selection preference matters.
- Rendering checks should include standard ASCII plus extended line-drawing and block glyphs, because the file explicitly claims PC graphics character support.

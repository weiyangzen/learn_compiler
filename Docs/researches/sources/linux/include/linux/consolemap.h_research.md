# Research: sources/linux/include/linux/consolemap.h

## Purpose
Declares console character translation and Unicode width/recomposition helpers used by the VT console layer.

## Important APIs/Data Structures
When `CONFIG_CONSOLE_TRANSLATIONS` is enabled, exported APIs include `inverse_translate()`, `set_translate()`, `conv_uni_to_pc()`, `conv_8bit_to_uni()`, `conv_uni_to_8bit()`, `console_map_init()`, `ucs_is_double_width()`, `ucs_is_zero_width()`, `ucs_recompose()`, and `ucs_get_fallback()`. When disabled, stub helpers return direct or fallback values. The APIs operate on `struct vc_data`, `enum translation_map`, glyphs, and Unicode code points.

## Control Flow
The console layer selects a translation map for a virtual console, converts input/output code points between console glyph space and Unicode/8-bit forms, and applies width/recomposition logic when rendering text.

## Dependencies
The header depends on `linux/types.h`, `struct vc_data`, and translation-map definitions from the VT/UAPI side. Behavior is gated by `CONFIG_CONSOLE_TRANSLATIONS`.

## Integration Points
Used by VT rendering, keyboard/input translation, Unicode console output, fallback glyph handling, and width-sensitive cursor movement.

## Risks
Incorrect width or recomposition handling causes cursor drift and display corruption for combining or double-width characters. Stub behavior must remain reasonable for builds without translation tables. Conversion failures must be handled by callers.

## Test/Build Signals
Build with and without `CONFIG_CONSOLE_TRANSLATIONS`. Runtime signals include correct display of 8-bit maps, Unicode fallback glyphs, combining marks, zero-width characters, and double-width characters on virtual consoles.

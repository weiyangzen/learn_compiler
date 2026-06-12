# Research: sources/linux/include/video/pixel_format.h

## Purpose
`pixel_format.h` defines a small generic pixel-format description and comparison helpers for indexed and RGB-style formats.

## Important APIs/Data Structures
`struct pixel_format` stores bits per pixel, whether the format is indexed, and either an index bitfield or alpha/red/green/blue bitfields with offset and length. Format initializer macros include `PIXEL_FORMAT_C8`, `PIXEL_FORMAT_XRGB1555`, `PIXEL_FORMAT_RGB565`, `PIXEL_FORMAT_RGB888`, `PIXEL_FORMAT_XRGB8888`, `PIXEL_FORMAT_XBGR8888`, and `PIXEL_FORMAT_XRGB2101010`. `pixel_format_cmp()` orders two descriptions with memcmp-like semantics, and `pixel_format_equal()` returns equality.

## Control Flow
Callers instantiate known formats with the macros or fill `struct pixel_format` manually. They compare formats by first checking bits-per-pixel and indexed status, then comparing either index fields or alpha/red/green/blue fields in order.

## Dependencies
The header uses `bool` but does not include a bool definition. Including contexts must provide it, normally through Linux type headers.

## Integration Points
It integrates with display/framebuffer code that needs a compact format descriptor independent of a hardware-specific register map. The comparison helpers can support lookup tables, mode matching, or format equality checks.

## Risks
The comparison helper subtracts unsigned-char fields into `int`, which is fine for ordering but not a semantic distance. For non-indexed formats it compares alpha first, so two opaque RGB formats with different unused alpha offsets/lengths will compare different. Initializer macros are brace initializers, so they must be used in compatible initialization contexts.

## Test/Build Signals
Build signals are compilation in users that include a bool definition. Unit-style signals would include equality for identical macros, inequality for RGB versus BGR layouts, and indexed comparisons using the index bitfield instead of color fields.

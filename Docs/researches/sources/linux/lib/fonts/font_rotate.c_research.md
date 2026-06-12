# Research: sources/linux/lib/fonts/font_rotate.c

## Purpose

This file implements bitmap glyph and font rotation helpers for Linux console fonts. It supports clockwise 90-degree, 180-degree, and clockwise 270-degree rotation of individual glyphs, plus whole-font rotation by a configurable number of 90-degree steps.

The helpers operate on packed monochrome glyph data where bits are addressed left-to-right within byte-aligned scanlines. Exported symbols make the rotation functions available to other kernel components.

## Important APIs/Data Structures

- `font_glyph_bit_pitch(width)` rounds a glyph width up to the next byte boundary in bits using `round_up(width, 8)`.
- `__font_glyph_pos(x, y, bit_pitch, bit)` converts an `(x, y)` pixel coordinate to a byte offset and bit mask. Bit position zero is the most significant bit, represented by `0x80`.
- `font_glyph_test_bit()` reads a source pixel from packed glyph data.
- `font_glyph_set_bit()` writes a destination pixel into packed glyph data.
- `font_glyph_rotate_90()`, `font_glyph_rotate_180()`, and `font_glyph_rotate_270()` are exported single-glyph APIs. They clear the destination buffer before calling the internal rotation implementation.
- `font_data_rotate()` is the exported whole-font API. It accepts a `font_data_t *`, visible glyph dimensions, glyph count, rotation step count, and an optional reusable buffer plus buffer-size pointer.

## Control Flow

For single glyph rotation:

1. The public function computes the required output glyph size with `font_glyph_size()`.
2. It zeroes the output buffer with `memset()`.
3. It delegates to the matching internal `__font_glyph_rotate_*()` routine.
4. The internal routine scans every source `(x, y)` coordinate and tests whether the source bit is set.
5. Set bits are mapped to their rotated destination coordinates and written with `font_glyph_set_bit()`.

For whole font rotation in `font_data_rotate()`:

1. It obtains the source glyph buffer with `font_data_buf(fd)`.
2. It normalizes `steps` with `steps %= 4`.
3. It computes source and destination cell sizes, flipping width and height for 90-degree and 270-degree rotations.
4. It checks `charcount * d_cellsize` with `check_mul_overflow()`.
5. It either reuses the caller-provided buffer or allocates a new one with `kmalloc_array()`, freeing the old buffer after successful allocation.
6. It copies data for zero steps or iterates over every glyph and applies the selected internal rotation helper.
7. It returns the output buffer or an error pointer.

## Dependencies

- Kernel headers:
  - `<linux/errno.h>` for error codes.
  - `<linux/export.h>` for `EXPORT_SYMBOL_GPL`.
  - `<linux/math.h>` for `round_up`.
  - `<linux/overflow.h>` for `check_mul_overflow`.
  - `<linux/slab.h>` for `kmalloc_array`, `kfree`, and `GFP_KERNEL`.
  - `<linux/string.h>` for `memset()` and `memcpy()`.
- Local dependency: `"font.h"` for `font_data_t`, `font_data_buf()`, and `font_glyph_size()`.

## Integration Points

The exported symbols are:

- `font_glyph_rotate_90`
- `font_glyph_rotate_180`
- `font_glyph_rotate_270`
- `font_data_rotate`

The individual glyph functions are useful when a caller already manages glyph buffers and dimensions. `font_data_rotate()` is the higher-level integration point for display orientation changes: it rotates an entire font's glyph data and supports buffer reuse to avoid repeated allocations when orientation changes over time.

The returned buffer from `font_data_rotate()` is explicitly raw glyph data in the `font_data_buf()` layout, not a complete `font_data_t` object.

## Risks

- Callers of single-glyph rotation must provide an output buffer large enough for the rotated dimensions. The file documents this, but the public glyph functions do not validate the buffer size.
- Coordinate mapping includes `shift` compensation for byte-padded glyph widths and heights. Incorrect visible dimensions would shift output pixels or drop glyph columns/rows.
- `font_data_rotate()` frees the old `buf` only after successful allocation, which preserves the old buffer on allocation failure, but callers must handle error pointers correctly.
- If `bufsize` is `NULL`, the allocation path can still allocate and return a buffer, but the caller will not receive the resulting size.
- The loops are proportional to `charcount * width * height`, so very large dimensions or glyph counts may be expensive even when allocation succeeds.

## Test/Build Signals

- Build signals include successful resolution of `font_glyph_size()`, `font_data_buf()`, kernel allocation helpers, overflow helpers, and exported symbol machinery.
- Functional tests should cover all four normalized `steps` values: 0, 1, 2, and 3.
- Edge cases should include widths and heights that are not multiples of 8, because `shift` and byte pitch handling are central to correctness.
- Buffer reuse tests should verify both reuse when `size <= *bufsize` and replacement when the existing buffer is too small.
- Failure-path tests should exercise multiplication overflow and allocation failure handling where the test environment permits it.

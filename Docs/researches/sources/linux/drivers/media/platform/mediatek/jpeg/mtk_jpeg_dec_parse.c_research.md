# Research: sources/linux/drivers/media/platform/mediatek/jpeg/mtk_jpeg_dec_parse.c

## Purpose
Parses enough JPEG bitstream metadata to configure the MediaTek decoder. It scans marker segments until baseline SOF0 and extracts dimensions, component IDs, sampling factors, and quantization table indices.

## Important APIs/Data Structures
Public API is `mtk_jpeg_parse(struct mtk_jpeg_dec_param *param, u8 *src_addr_va, u32 src_size)`. Internally `struct mtk_jpeg_stream` tracks byte buffer, size, and current cursor. Helpers `read_byte`, `read_word_be`, and `read_skip` implement bounded sequential reads.

## Control Flow
`mtk_jpeg_parse` calls `mtk_jpeg_do_parse`; the parser skips non-marker bytes, collapses marker fill bytes, ignores standalone markers, skips unknown variable-length segments, and handles `JPEG_MARKER_SOF0`. Once SOF0 is valid, it calls `mtk_jpeg_dec_fill_param` to derive hardware-ready decode fields.

## Dependencies
Depends on Linux JPEG marker definitions from `<media/jpeg.h>`, V4L2 pixel definitions, and decoder parameter filling from `mtk_jpeg_dec_hw.h`.

## Integration Points
Feeds source metadata into decoder hardware setup. The output `mtk_jpeg_dec_param` is later consumed by queue negotiation and register programming.

## Risks
Only SOF0 baseline parsing is implemented. The component ID error check compares unsigned storage against `-1`, so malformed streams rely on loop exit behavior rather than a clean per-field error. Segment skipping consumes byte by byte and stops only at buffer bounds.

## Test/Build Signals
Build signal is successful inclusion of media JPEG helpers. Runtime tests should cover truncated streams, standalone markers, unsupported component counts, grayscale, and valid 420/422/444 baseline files.

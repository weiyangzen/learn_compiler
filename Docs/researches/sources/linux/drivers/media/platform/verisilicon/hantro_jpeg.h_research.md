# Research: sources/linux/drivers/media/platform/verisilicon/hantro_jpeg.h

## Purpose
`hantro_jpeg.h` declares the small JPEG helper contract shared between JPEG header assembly and encoder register programming.

## Important APIs/Data Structures
- `JPEG_HEADER_SIZE` is the fixed software header length, currently 624 bytes.
- `JPEG_QUANT_SIZE` is the number of entries in each JPEG quantization table, 64.
- `struct hantro_jpeg_ctx` carries width, height, quality, output header buffer pointer, and two hardware-ordered quantization tables.
- `hantro_jpeg_header_assemble()` is declared for encoder code.

## Control Flow
The header has no executable flow. Encoder code initializes `struct hantro_jpeg_ctx`, calls `hantro_jpeg_header_assemble()`, then writes the generated hardware quant tables to encoder registers.

## Dependencies
No explicit includes are present; users must include it in contexts where basic C types and declarations are available. The implementation in `hantro_jpeg.c` enforces the header size constant against its template.

## Integration Points
- `hantro_jpeg.c` implements the declared helper and fills the struct fields.
- `hantro_h1_jpeg_enc.c` consumes `JPEG_HEADER_SIZE` through format metadata and the generated quantization tables through `struct hantro_jpeg_ctx`.

## Risks
- `buffer` must point to a writable capture buffer of at least `JPEG_HEADER_SIZE` bytes.
- Width/height/quality are plain ints and rely on upstream V4L2 validation.
- Changing `JPEG_HEADER_SIZE` requires synchronizing `hantro_jpeg.c`, format tables, and encoder output address calculations.

## Test/Build Signals
- Build validates the declaration against `hantro_jpeg.c` and encoder call sites.
- Runtime validation is tied to JPEG encode tests that verify header size, payload offset, and quantization table programming.

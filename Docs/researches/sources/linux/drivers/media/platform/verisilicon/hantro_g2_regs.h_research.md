# Research: sources/linux/drivers/media/platform/verisilicon/hantro_g2_regs.h

## Purpose
`hantro_g2_regs.h` defines G2 decoder register offsets and typed bitfield descriptors for HEVC and VP9 decoding. Unlike the G1 header, most fields are represented as `struct hantro_reg` values consumed by generic register write helpers.

## Important APIs/Data Structures
- `G2_SWREG(nr)` maps register numbers to byte offsets.
- `G2_DEC_REG(b, s, m)` creates a `struct hantro_reg` descriptor with base register, shift, and mask.
- Interrupt/status bits define ready, abort, bus, buffer, decode error, timeout, IRQ, abort enable, IRQ disable, and decoder enable fields.
- Mode constants `HEVC_DEC_MODE` and `VP9_DEC_MODE` select codec operation.
- Register descriptors cover stream swapping, output/ref compression, dimensions, bit depths, HEVC coding-tool flags, HEVC reference lists/POC deltas, VP9 segmentation/filter/reference scale/quant/probability fields, bus width, burst, clock gate, downscaling, and stream-buffer metadata.
- Address macros define output/reference luma/chroma/MV/compression buffers, tile buffers, stream, scaling list, VP9 probabilities/counts, and postprocessor output.

## Control Flow
The header has no execution flow. G2 codec files call `hantro_reg_write()` with descriptors from this header, while address writes use fixed offset macros with `hantro_write_addr()`.

## Dependencies
It includes `hantro.h` for `struct hantro_reg`. Callers rely on Linux bit macros through the included headers.

## Integration Points
- `hantro_g2.c` uses interrupt fields and clock-gate descriptors.
- `hantro_g2_hevc_dec.c` uses HEVC descriptors and buffer-address macros.
- `hantro_g2_vp9_dec.c` uses VP9 descriptors and legacy/new register variants.
- `hantro_postproc.c` uses downscale and raster-scan output descriptors/macros.

## Risks
- Some descriptors intentionally overlap the same register bits for HEVC and VP9 or legacy/new cores; callers must select the right descriptor for the active codec and variant.
- `g2_timemout_*` names appear misspelled but are unused in this subset; renaming would require checking all call sites.
- Address macros assume the 32-bit DMA write convention used by `hantro_write_addr()`.

## Test/Build Signals
- Build validates descriptor names at call sites.
- Runtime validation needs hardware decode tests and register traces because descriptor shifts/masks can compile even when semantically wrong.

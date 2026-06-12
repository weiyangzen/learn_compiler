# Research: sources/linux/drivers/media/platform/verisilicon/hantro_h1_regs.h

## Purpose
`hantro_h1_regs.h` defines register offsets and bitfield macros for the H1 encoder block. The file includes JPEG-relevant registers used by this subset and broader H.264/VP8 encoder definitions used elsewhere in the driver.

## Important APIs/Data Structures
- Interrupt and AXI control bits define frame-ready, interrupt disable/status, endian/swap controls, clock gating, and burst length.
- Address registers cover output stream/control, reference/reconstructed buffers, input planes, CABAC/MV output, VP8 probability/count/DCT/segment-map areas, and stabilization output.
- `H1_REG_ENC_CTRL` macros select dimensions, picture type, codec mode (`JPEG`, `VP8`, `H264`), timeout/NAL mode, and encoder enable.
- `H1_REG_IN_IMG_CTRL` macros encode input row length, overfill/crop, and source format.
- JPEG quantization registers are exposed by `H1_REG_JPEG_LUMA_QUAT(i)` and `H1_REG_JPEG_CHROMA_QUAT(i)`.

## Control Flow
This header has no control flow. H1 encoder code composes values with macros and writes MMIO registers through `vepu_write*()`.

## Dependencies
The header assumes bit macros are available through including files. It is included by H1 encoder implementation files such as `hantro_h1_jpeg_enc.c`.

## Integration Points
- `hantro_h1_jpeg_enc.c` uses JPEG mode, source image control, AXI control, stream limit, input/output addresses, and quantization registers.
- Other encoder paths outside this subset use H.264 and VP8 encoder control definitions.
- Common register helpers in `hantro.h` write these offsets relative to `vpu->enc_base`.

## Risks
- Macros generally do not mask inputs, so callers must pass values already within hardware field widths.
- The register map mixes multiple codecs, and some offsets are reused by mode-specific functions; changing one use requires checking all encoder modes.
- JPEG quantization register ordering is hardware-sensitive and must match the encoder run code's contiguous write order.

## Test/Build Signals
- Build verifies macro availability for encoder files.
- Runtime validation comes from successful JPEG/H1 encode jobs, correct interrupts, sane output payload lengths, and register debug traces for `hantro_debug` level 6.

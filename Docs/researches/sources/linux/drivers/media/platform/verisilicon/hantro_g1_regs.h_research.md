# Research: sources/linux/drivers/media/platform/verisilicon/hantro_g1_regs.h

## Purpose
`hantro_g1_regs.h` defines register offsets and bitfield-construction macros for the G1 decoder and G1 postprocessor blocks. It is the hardware contract used by G1 H.264, MPEG-2, VP8, interrupt/reset, and postprocessor code.

## Important APIs/Data Structures
- `G1_SWREG(nr)` maps software register numbers to byte offsets.
- Decoder register offsets include interrupt/config/control registers, stream/destination/reference addresses, valid/long-term reference maps, qtable/DMV addresses, prediction/filter/ref-buffer controls, and soft reset.
- Bitfield macros encode H.264, MPEG-2, VP8, JPEG/progressive JPEG, and other legacy mode fields into shared G1 decoder registers.
- Postprocessor register offsets and bitfields define PP interrupt/config, input/output base addresses, dimensions, format conversion, display width, and fuse registers.

## Control Flow
The header has no control flow. Codec run functions compose register values by OR-ing these macros, then write them through `vdpu_write*()` or `hantro_reg_write*()`. The IRQ handler reads and clears `G1_REG_INTERRUPT`; reset writes `G1_REG_SOFT_RESET`.

## Dependencies
It assumes Linux `BIT()` and `GENMASK()` style macros are available from including files. It is included by G1 codec files and `hantro_postproc.c`.

## Integration Points
- `hantro_g1.c` uses interrupt, config, and soft-reset definitions.
- `hantro_g1_h264_dec.c`, `hantro_g1_mpeg2_dec.c`, and `hantro_g1_vp8_dec.c` use decoder control, reference, and address fields.
- `hantro_postproc.c` maps selected PP fields into `struct hantro_postproc_regs`.

## Risks
- Many bit names alias the same underlying bits for different codecs; accidental reuse outside the intended mode can silently program wrong semantics.
- Several macros mask inputs while others assume callers pass valid ranges; callers must validate/control values from V4L2 controls.
- Register layout changes for a new G1-like core would require either guarded variants or a separate register header.

## Test/Build Signals
- Build failures usually appear as missing macros when codec code changes.
- Runtime register tracing via `hantro_debug` bit 6 can confirm composed values. Codec conformance tests are needed because macro misuse often compiles cleanly but fails only in hardware behavior.

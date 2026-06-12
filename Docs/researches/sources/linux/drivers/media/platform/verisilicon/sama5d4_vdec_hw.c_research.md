# Research: sources/linux/drivers/media/platform/verisilicon/sama5d4_vdec_hw.c

## Purpose
This file defines the Microchip/Atmel SAMA5D4 Hantro VDEC variant. It advertises supported decode and postprocess formats and maps MPEG-2, VP8, and H.264 modes to common Hantro G1 codec backends.

## Important APIs/Data Structures
- `sama5d4_vdec_fmts[]` advertises NV12 output plus MPEG-2 slice, VP8 frame, and H.264 slice compressed formats up to HD limits.
- `sama5d4_vdec_postproc_fmts[]` advertises YUYV postprocessed output.
- `sama5d4_vdec_codec_ops[]` maps modes to `hantro_g1_*_dec_run`, `hantro_g1_reset`, and codec init/exit helpers.
- `sama5d4_irqs[]` defines a single `"vdec"` IRQ using `hantro_g1_irq`.
- `sama5d4_vdec_variant` exports the complete Hantro variant.

## Control Flow
There is no dynamic codec programming in this file. The Hantro core consumes `sama5d4_vdec_variant` during probe and later dispatches decode contexts to the common G1 backends based on negotiated codec mode.

## Dependencies
The file includes `hantro.h` and depends on common Hantro G1 MPEG-2, VP8, H.264, reset, IRQ, and postprocessor implementations. It also depends on the V4L2 pixel format constants visible through Hantro headers.

## Integration Points
The exported variant is selected by platform match code outside this file. Its postprocessor ops point to `hantro_g1_postproc_ops`, and its clock name is `"vdec_clk"`.

## Risks
Format limits and step sizes must match SAMA5D4 hardware capability. Codec mask, format table, and codec ops must stay aligned or userspace can negotiate an unsupported mode. The single IRQ and clock names must match platform resources.

## Test/Build Signals
Build signals are successful compilation and linkage with common G1 Hantro code. Runtime signals include SAMA5D4 probe, format enumeration up to HD, working MPEG-2/VP8/H.264 decode, postprocessed YUYV output, and `hantro_g1_irq` frame completion.

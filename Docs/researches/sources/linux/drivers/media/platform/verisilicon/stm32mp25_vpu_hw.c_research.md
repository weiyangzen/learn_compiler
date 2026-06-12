# Research: sources/linux/drivers/media/platform/verisilicon/stm32mp25_vpu_hw.c

## Purpose
This file defines STM32MP25 Hantro VPU decoder and encoder variants. It advertises VP8/H.264 decode support and JPEG encode support, with STM32-specific encoder interrupt and reset handling.

## Important APIs/Data Structures
- `stm32mp25_vdec_fmts[]` advertises NV12 output, VP8 frame input, and H.264 slice input up to FHD.
- `stm32mp25_venc_fmts[]` advertises YUV420M, NV12M, YUYV, UYVY sources and JPEG output up to 4K dimensions.
- `stm32mp25_venc_irq()` handles H1 encoder completion and calls `hantro_irq_done()`.
- `stm32mp25_venc_reset()` resets the encoder through `reset_control_reset(vpu->resets)`.
- `stm32mp25_vdec_codec_ops[]` and `stm32mp25_venc_codec_ops[]` map modes to common Hantro G1/H1 backends.
- `stm32mp25_vdec_variant` and `stm32mp25_venc_variant` export separate decode and encode variants.

## Control Flow
The Hantro core selects either decode or encode variant at probe. Decode contexts dispatch to common G1 VP8/H.264 functions and reset through `hantro_g1_reset`. JPEG encode contexts dispatch to `hantro_h1_jpeg_enc_run()`, use the STM32 reset hook, and complete in `stm32mp25_venc_irq()`, which reads and clears `H1_REG_INTERRUPT`.

## Dependencies
The file includes Hantro core, JPEG helpers, and H1 register definitions. It depends on reset-control support through fields in `struct hantro_dev`, common G1/H1 codec implementations, and V4L2 format constants.

## Integration Points
The decoder variant uses IRQ name `"vdec"` and clock `"vdec-clk"`. The encoder variant uses IRQ name `"venc"` and clock `"venc-clk"`. The JPEG encoder format table reuses Rockchip/Hantro encoder format codes for source layouts.

## Risks
Decode and encode variants are separate; mixing resources or compatible matches would expose the wrong formats. The encoder IRQ clears only the H1 interrupt bit, so status-bit definitions must match STM32MP25 integration. Reset relies on `vpu->resets` being valid for the encoder variant.

## Test/Build Signals
Build signals include linkage with Hantro G1 decode and H1 JPEG encode backends. Runtime signals include successful STM32MP25 decode/encode probe, correct IRQ names and clock acquisition, working VP8/H.264 decode, JPEG encode payload completion, and reset-control operation.

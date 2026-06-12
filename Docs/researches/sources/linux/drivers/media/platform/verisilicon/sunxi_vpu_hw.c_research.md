# Research: sources/linux/drivers/media/platform/verisilicon/sunxi_vpu_hw.c

## Purpose
This file defines the Allwinner/Sunxi Hantro G2 VP9 decoder variant. It advertises tiled NV12/P010 decode formats, linear postprocessed formats, clock setup, reset behavior, and G2 VP9 codec operations.

## Important APIs/Data Structures
- `sunxi_vpu_dec_fmts[]` advertises `V4L2_PIX_FMT_NV12_4L4`, `V4L2_PIX_FMT_P010_4L4`, and `V4L2_PIX_FMT_VP9_FRAME`.
- `sunxi_vpu_postproc_fmts[]` advertises linear NV12 and P010 postprocessed outputs.
- `sunxi_vpu_hw_init()` sets the module clock to 300 MHz.
- `sunxi_vpu_reset()` resets hardware through `reset_control_reset(vpu->resets)`.
- `sunxi_vpu_codec_ops[]` maps `HANTRO_MODE_VP9_DEC` to common G2 VP9 run/done/init/exit functions.
- `sunxi_vpu_variant` exports the full variant.

## Control Flow
Probe-time Hantro code consumes the variant, requests `"mod"` and `"bus"` clocks, calls init to set the module clock, and configures the common G2 IRQ. Decode contexts use the VP9 G2 backend, and reset requests are routed to `sunxi_vpu_reset()`.

## Dependencies
The file includes Linux clock support and `hantro.h`. It depends on common Hantro G2 VP9 decode, G2 IRQ, G2 postprocessor, and reset-control infrastructure.

## Integration Points
The variant sets `.postproc_ops = &hantro_g2_postproc_ops`, `.double_buffer = 1`, `.legacy_regs = 1`, and `.late_postproc = 1`, which influence common Hantro G2 scheduling/register behavior. Its unnamed IRQ entry uses `hantro_g2_irq`.

## Risks
The 300 MHz clock rate is hard-coded and must be valid for the target SoC clock tree. Format step size is 32 instead of the common macroblock step, reflecting G2 tiling constraints; changing it can break format negotiation. Variant flags for double buffering, legacy registers, and late postprocessing are hardware-behavior switches and should remain synchronized with the common G2 backend.

## Test/Build Signals
Build signals are successful compilation with G2 VP9 support. Runtime signals include Sunxi VPU probe, clock-rate programming, VP9 stateless decode, postprocessed NV12/P010 output, reset-control operation, and clean `hantro_g2_irq` completion.

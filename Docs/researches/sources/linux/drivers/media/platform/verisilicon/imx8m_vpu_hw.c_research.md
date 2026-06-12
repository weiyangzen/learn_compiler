# Research: sources/linux/drivers/media/platform/verisilicon/imx8m_vpu_hw.c

## Purpose
This file describes NXP i.MX8M Hantro VPU hardware variants: control-register setup, runtime resume, supported decode/postprocess formats, codec operation tables, interrupt names, clock/register names, and exported `struct hantro_variant` instances for i.MX8MQ/i.MX8MM G1 and G2 blocks.

## Important APIs/Data Structures
- Control register offsets and bits: `CTRL_SOFT_RESET`, `RESET_G1`, `RESET_G2`, `CTRL_CLOCK_ENABLE`, `CLOCK_G1`, `CLOCK_G2`, and fuse register offsets.
- `imx8m_soft_reset()` and `imx8m_clk_enable()`: helper routines that manipulate the shared control register block.
- `imx8mq_runtime_resume()`: enables clocks, resets/enables G1 and G2, writes fuse registers, then disables clocks.
- Format tables: `imx8m_vpu_dec_fmts`, `imx8m_vpu_postproc_fmts`, `imx8m_vpu_g2_dec_fmts`, and `imx8m_vpu_g2_postproc_fmts`.
- Codec op tables: `imx8mq_vpu_codec_ops`, `imx8mq_vpu_g1_codec_ops`, and `imx8mq_vpu_g2_codec_ops`.
- Exported variants: `imx8mq_vpu_variant`, `imx8mq_vpu_g1_variant`, `imx8mq_vpu_g2_variant`, and `imx8mm_vpu_g1_variant`.

## Control Flow
For the combined i.MX8MQ VPU, `imx8mq_vpu_hw_init()` records the control register base as the last mapped register region. Runtime resume prepares and enables all declared clocks, pulses reset bits for both G1 and G2, enables their clock gates in the control block, writes permissive fuse values, and disables the clocks again.

Variant selection is declarative. Each exported `hantro_variant` supplies format arrays, codec bitmasks, codec ops, IRQs, clock names, and register names. G1 variants expose MPEG2, VP8, and H.264 decode paths; G2 exposes HEVC and VP9 plus G2 postprocessed NV12/P010 formats. Codec ops dispatch run/reset/init/exit/done callbacks through mode-indexed arrays.

## Dependencies
- Includes Linux clock and delay APIs.
- Includes local Hantro headers for device, variants, codec ops, G1/G2 register paths, and JPEG/Hantro common definitions.
- Uses functions named in the codec op tables, including G1 MPEG2/VP8/H.264 and G2 HEVC/VP9 run/init/exit/reset/done helpers.
- Format tables use V4L2 fourccs and Hantro frame-size constants.

## Integration Points
- The platform probe code selects one of the exported variants from compatible data.
- `hantro_v4l2.c` consumes variant format tables during format enumeration and negotiation.
- Streaming startup uses `variant->codec_ops[codec_mode]` to call the init/run/reset/exit functions declared here.
- Shared-resource entries connect split G1/G2 devices for i.MX8MQ when represented as separate platform devices.
- Interrupt routing is represented by `imx8mq_irqs` and `imx8mq_g2_irqs`.

## Risks
- Incorrect format limits or alignment steps would propagate directly into V4L2 negotiation and buffer sizing.
- Combined versus split variants differ in clocks, registers, reset behavior, and shared resources; mixing them would break runtime PM or register access.
- The combined variant writes fuse registers to `0xffffffff`; if hardware assumptions change, advertised codec capability may not match silicon behavior.
- G2 raw tiled formats use depth matching, while postprocessed formats also match depth; bad depth metadata would break 10-bit HEVC/VP9 negotiation.
- Codec op array indices must match `enum hantro_codec_mode` values.

## Test/Build Signals
- Build catches missing exported variant symbols, callback names, and format constants.
- Device-tree boot on i.MX8MQ/i.MX8MM should validate clock names, IRQ names, register mapping, and compatible-based variant selection.
- V4L2 format enumeration should show the expected G1/G2 formats and postprocessed formats for the selected variant.
- Runtime decode tests for MPEG2/VP8/H.264/HEVC/VP9 validate that codec ops, resets, and postprocessor paths are wired correctly.

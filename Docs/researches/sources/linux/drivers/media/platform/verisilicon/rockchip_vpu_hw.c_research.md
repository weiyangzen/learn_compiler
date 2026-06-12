# Research: sources/linux/drivers/media/platform/verisilicon/rockchip_vpu_hw.c

## Purpose
This file defines Rockchip Hantro VPU variant descriptions. It lists supported formats, codec operation tables, IRQ handlers, reset/init hooks, clock names, postprocessor formats, and exported `hantro_variant` instances for Rockchip SoCs.

## Important APIs/Data Structures
- Format arrays include `rockchip_vpu_enc_fmts`, `rockchip_vpu1_postproc_fmts`, `rockchip_vpu981_postproc_fmts`, `rk3066_vpu_dec_fmts`, `rk3288_vpu_dec_fmts`, `rockchip_vdpu2_dec_fmts`, `rk3399_vpu_dec_fmts`, and `rockchip_vpu981_dec_fmts`.
- IRQ handlers include `rockchip_vpu1_vepu_irq()`, `rockchip_vpu2_vdpu_irq()`, `rockchip_vpu2_vepu_irq()`, and `rk3588_vpu981_irq()`.
- Reset/init hooks include clock-rate setup and codec-specific soft reset functions for VPU1, VDPU2, VEPU2, and RK3066.
- Codec ops arrays map Hantro modes to backend run/reset/init/exit/done functions.
- Exported variants include rk3036, rk3066, rk3288, rk3328, rk3399, rk3568 VEPU, rk3568 VPU, px30, and rk3588 VPU981.

## Control Flow
At runtime the Hantro platform driver selects one exported variant by device match. The core uses that variant to enumerate formats, request clocks/IRQs, call optional init, select codec ops for a context, and dispatch IRQ completion. IRQ handlers read status, derive `VB2_BUF_STATE_DONE` or `VB2_BUF_STATE_ERROR`, clear hardware interrupt/control registers, and call `hantro_irq_done()`.

## Dependencies
The file includes clock support plus Hantro core and register headers for G1, H1, VPU2, and VPU981. It depends on backend functions implemented in sibling codec files and common Hantro codec modules.

## Integration Points
This is the central Rockchip binding layer between SoC compatibles and codec backend files. It connects `rockchip_vpu2_hw_*` functions to VDPU2/VEPU2 variants and `rockchip_vpu981_hw_av1_dec.c` to the RK3588 AV1-only variant. Format table fields such as `codec_mode`, `enc_fmt`, `max_depth`, `match_depth`, `postprocessed`, and frame-size limits are consumed by Hantro V4L2 negotiation.

## Risks
Variant tables are easy to misconfigure: codec masks must match codec ops and advertised formats. RK3399 intentionally disables H.264 in the codec mask despite having ops table entries, so changing that mask affects userspace codec selection. Clock names and IRQ names must match device tree resources. IRQ handlers assume specific status bits for success; wrong register constants can mark failed frames as done or vice versa.

## Test/Build Signals
Build signals include successful linkage against all referenced backend functions and exported variants. Runtime signals include correct format enumeration per SoC, successful probe with expected clocks/IRQs, reset behavior for each codec, and buffer completion through the right IRQ handler.

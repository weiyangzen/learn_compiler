# Research: sources/linux/drivers/media/platform/verisilicon/rockchip_vpu2_regs.h

## Purpose
This header defines Rockchip VPU2 VEPU/VDPU register offsets and bitfield macros used by the Rockchip Hantro encoder and decoder backends. It is a hardware contract file rather than executable logic.

## Important APIs/Data Structures
- `VEPU_REG_*` macros cover encoder-side register offsets and field encoders for JPEG, VP8/H.264-oriented controls, source planes, output stream, AXI, crop/overfill, quantization, ROI, and interrupts.
- `VDPU_REG_*` macros cover decoder-side offsets and bitfields for interrupts, AXI/config, H.264, VP8, reference buffers, stream buffers, picture dimensions, and filter/quant controls.
- Function-like macros generally mask inputs before shifting, such as `VEPU_REG_AXI_CTRL_BURST_LEN(x)` or `VDPU_REG_DEC_CTRL6_POC_LENGTH(x)`.
- The include guard is `ROCKCHIP_VPU2_REGS_H_`.

## Control Flow
There is no runtime control flow. The header is consumed at compile time by codec backends that combine register constants into `vepu_write*()` and `vdpu_write*()` calls.

## Dependencies
The header assumes kernel bit macros such as `BIT()` are visible through includers. It has no explicit include dependencies in the file itself.

## Integration Points
`rockchip_vpu2_hw_jpeg_enc.c` includes this header for VEPU2 JPEG input, output, qtable, endian, AXI, and start registers. `rockchip_vpu_hw.c` includes it for reset and interrupt handling. Some decoder files also define local register aliases instead of using all shared macros, so this header is only part of the VDPU2 register description surface.

## Risks
Register headers are high blast-radius: a wrong mask, shift, or offset can break multiple codecs. Some macro names contain apparent spelling inconsistencies such as `BIRST`, and typo-like definitions should be treated carefully because they may still match existing call sites. The header mixes overlapping register offsets for different codec modes, so users must only apply fields valid for the current hardware mode.

## Test/Build Signals
Build signals are compiler acceptance of all users of these macros. Runtime signals are indirect: JPEG encode, VP8/H.264/MPEG-2 decode, reset, and interrupt paths must continue to program the expected hardware registers successfully.

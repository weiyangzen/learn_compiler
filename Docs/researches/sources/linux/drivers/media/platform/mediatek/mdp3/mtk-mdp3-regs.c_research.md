# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mtk-mdp3-regs.c

## Purpose
Implements MDP3 format negotiation, crop/compose validation, scaling checks, V4L2-to-MDP color profile mapping, and conversion of vb2 buffers into firmware `img_input` and `img_output` payloads.

## Important APIs/Data Structures
Public helpers are `mdp_enum_fmt_mplane`, `mdp_try_fmt_mplane`, `mdp_map_ycbcr_prof_mplane`, `mdp_try_crop`, `mdp_check_scaling_ratio`, `mdp_check_pp_enable`, `mdp_set_src_config`, `mdp_set_dst_config`, and `mdp_frameparam_init`. Internal helpers find formats, clamp/align rectangles, compute hardware strides and plane sizes, prepare image buffers, convert fractional subpixels, and encode rotation/flip.

## Control Flow
Format negotiation selects a platform-supported `mdp_format`, clamps width and height to per-context limits and alignment, fixes plane counts, and clamps `bytesperline`/`sizeimage`. Selection handling clamps crop or compose rectangles to aligned bounds. Streaming uses scaling checks before VPU initialization. Device-run calls source/destination config helpers to fill firmware buffers with dimensions, MDP color, YCbCr profile, DMA IOVAs, crop, compose, and orientation.

## Dependencies
Uses V4L2 common constraints, vb2 V4L2 and DMA-contig APIs, MDP core data, MDP mem2mem context, and `mtk-img-ipi.h` image structures. Format tables and limits are supplied by `struct mtk_mdp_driver_data` from platform data.

## Integration Points
This file is the conversion layer between userspace-visible V4L2 formats and firmware/hardware-native MDP descriptors. `mtk-mdp3-m2m.c` calls it during ioctl handling, streaming checks, frameparam initialization, and job construction.

## Risks
Stride and size calculations must match hardware expectations for planar, contiguous, block-mode, 10-bit, and UV-coplanar formats. `mdp_check_scaling_ratio` uses integer division and depends on nonzero rectangles. Color profile mapping collapses unsupported or default colorspaces to BT.601 behavior. DMA addresses are taken directly from vb2 planes, so queue memory type and plane counts must be valid.

## Test/Build Signals
V4L2 format and selection tests should show stable clamping and no under-sized planes. Runtime signals include correct DMA IOVA propagation, expected crop/compose in firmware parameters, and successful processing for RGB/YUV, rotation, flip, and scaling cases.

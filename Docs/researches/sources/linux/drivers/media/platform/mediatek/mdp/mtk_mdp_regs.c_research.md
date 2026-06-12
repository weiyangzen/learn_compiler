# Research: sources/linux/drivers/media/platform/mediatek/mdp/mtk_mdp_regs.c

## Purpose
Translates V4L2 context/frame state into the legacy MDP VPU shared-structure format.

## Important APIs/Data Structures
Implements `mtk_mdp_hw_set_input_addr`, `mtk_mdp_hw_set_output_addr`, `mtk_mdp_hw_set_in_size`, `mtk_mdp_hw_set_in_image_format`, `mtk_mdp_hw_set_out_size`, `mtk_mdp_hw_set_out_image_format`, `mtk_mdp_hw_set_rotation`, and `mtk_mdp_hw_set_global_alpha`. Defines local MDP color packing and mappings.

## Control Flow
The m2m worker calls these helpers before sending AP_MDP_PROCESS. Address helpers copy DMA addresses to `mdp_buffer`; size helpers copy original and cropped dimensions; image-format helpers map V4L2 formats to firmware color enums and plane sizes; misc helpers copy rotation, flips, and alpha controls.

## Dependencies
Depends on `mtk_mdp_core.h`, `mtk_mdp_regs.h`, V4L2 pixel formats, and `struct mdp_process_vsi` from the IPI ABI.

## Integration Points
The only consumer in this subset is `mtk_mdp_m2m_worker`, which fills `ctx->vpu.vsi` through these functions.

## Risks
Unknown formats map to `MDP_COLOR_UNKNOWN` after logging, but the process may still be sent. Strides are left zero for firmware calculation, so firmware and AP must agree on format semantics.

## Test/Build Signals
Validate by running supported NV12M, MT21C, YUV420M, and YVU420 jobs and checking VPU output. Unsupported formats should be rejected earlier by format negotiation.

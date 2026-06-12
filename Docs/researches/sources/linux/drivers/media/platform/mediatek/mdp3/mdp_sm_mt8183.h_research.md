# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mdp_sm_mt8183.h

## Purpose
Defines the packed SCP/AP shared-memory configuration layout for MT8183 MDP3 jobs.

## Important APIs/Data Structures
Defines `IMG_MAX_SUBFRAMES_8183` as 14 and packed structures for frame data, sub-frame regions, RDMA/RSZ/WROT/WDMA per-block data, ISP data, `img_compparam_8183`, and `img_config_8183`. The comment records the expected SCP prebuild MD5.

## Control Flow
No executable flow exists. SCP firmware writes or shares these layouts; AP-side CMDQ and component code access fields through `CFG_*` macros from `mtk-img-ipi.h`.

## Dependencies
Includes `mtk-mdp3-type.h` for common image, crop, region, offset, and component constants.

## Integration Points
Used by `mtk-img-ipi.h` as one arm of `union img_config`/`img_compparam`. `mtk-mdp3-comp.c` reads the per-component unions to generate CMDQ register writes.

## Risks
This is a packed firmware ABI. Any field order, width, packing, or sub-frame count mismatch with the SCP binary breaks command generation. MT8183 uses narrower 16-bit fields in several frame structures, unlike MT8195.

## Test/Build Signals
Successful SCP config exchange and MT8183 image processing validate the layout. Compile coverage catches missing field names used by component ops.

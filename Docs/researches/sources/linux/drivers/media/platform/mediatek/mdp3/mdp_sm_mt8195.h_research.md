# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mdp_sm_mt8195.h

## Purpose
Defines the packed SCP/AP shared-memory configuration layout for MT8195-style MDP3 jobs, also reused by related newer platform data.

## Important APIs/Data Structures
Defines `IMG_MAX_SUBFRAMES_8195` as 20 and packed frame/sub-frame structures plus block-specific data for RDMA, FG, HDR, AAL, RSZ, TDSHP, COLOR, OVL, PAD, TCC, WROT, WDMA, ISP, `img_compparam_8195`, and `img_config_8195`. The comment records the expected SCP prebuild MD5.

## Control Flow
No executable flow exists. AP-side code reads fields from SCP-generated config via `CFG_COMP(MT8195, ...)` and writes hardware command packets.

## Dependencies
Includes `mtk-mdp3-type.h`.

## Integration Points
Used by `mtk-img-ipi.h`, `mdp_cfg_data.c`, `mtk-mdp3-cmdq.c`, and `mtk-mdp3-comp.c` to interpret firmware-supplied MDP command parameters.

## Risks
As a firmware ABI, packed layout must match SCP exactly. It carries more components and 32-bit frame fields than MT8183, so cross-platform assumptions are dangerous. Adding new firmware fields requires coordinated AP and SCP changes.

## Test/Build Signals
Runtime image processing on MT8195/MT8188-style configurations, including advanced blocks such as HDR/AAL/FG/OVL/PAD, validates the layout.

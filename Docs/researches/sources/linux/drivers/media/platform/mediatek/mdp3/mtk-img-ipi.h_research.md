# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mtk-img-ipi.h

## Purpose
Defines the MDP3 image-processing IPI and shared data structures exchanged among the AP driver, SCP firmware, and CMDQ execution path.

## Important APIs/Data Structures
Defines IPI command IDs, packed address/time/pixel/buffer/input/output/frame-parameter structures, control flags, platform IDs, and `CFG_*` macros for selecting platform-specific config union members. `struct img_config` and `struct img_compparam` wrap MT8183 and MT8195 layouts.

## Control Flow
No executable flow exists. VPU/SCP code prepares `img_ipi_frameparam` and `img_config`; CMDQ/component code reads those structures with `CFG_CHECK`, `CFG_GET`, `CFG_ADDR`, and `CFG_COMP`.

## Dependencies
Includes `mdp_sm_mt8183.h`, `mdp_sm_mt8195.h`, and `mtk-mdp3-type.h`.

## Integration Points
Shared by MDP3 config data, CMDQ path construction, component register programming, and VPU/SCP transport files outside this work item.

## Risks
Packed structures and union access macros are firmware ABI. `CFG_*` macros return zero/NULL on invalid pointers, which can mask errors if callers do not validate platform and config bounds. Platform aliases define MT8188 as 8195-style.

## Test/Build Signals
Compile coverage across MDP3 and runtime SCP/CMDQ processing validate field names, packed sizes, and platform selection.

# Research: sources/linux/sound/soc/mediatek/common/mtk-afe-platform-driver.c

## Purpose

This file implements the common MediaTek AFE PCM platform component, including sub-DAI aggregation, control/widget/route registration, PCM pointer reporting, and buffer allocation.

## Important APIs and Data Structures

- `mtk_afe_combine_sub_dai()` concatenates DAI driver arrays from `afe->sub_dais`.
- `mtk_afe_add_sub_dai_control()` registers controls, DAPM widgets, and DAPM routes from each sub-DAI.
- `mtk_afe_pcm_pointer()` computes the PCM pointer from current and base memif registers.
- `mtk_afe_pcm_new()` configures managed DMA buffers.
- `mtk_afe_pcm_platform` is the exported component driver.

## Control Flow

Component probe initializes the component regmap and adds sub-DAI controls if the list is initialized. Pointer reads memif current/base registers and converts byte offset to frames, defaulting to zero on read errors. PCM creation preallocates full buffers only when `afe->preallocate_buffers` is set.

## Dependencies

The file depends on `struct mtk_base_afe`, list management, regmap, ASoC component/DAPM APIs, and the hardware constraints stored in `afe->mtk_afe_hardware`.

## Integration Points

MediaTek SoC drivers register this component as `AFE_PCM_NAME` and use its exported helpers to combine modular DAI blocks into one component.

## Risks

Sub-DAI copying is shallow, so source DAI arrays and referenced ops must remain valid. Pointer calculation assumes current pointer is greater than or equal to base and does not wrap internally. Uninitialized sub-DAI lists are detected by raw list pointers.

## Test and Build Signals

Runtime signals include component probe success, added DAPM controls/routes, allocated PCM buffers, and advancing PCM pointers from memif current registers.

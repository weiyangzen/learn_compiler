# Research: sources/linux/sound/soc/mediatek/common/mtk-afe-platform-driver.h

## Purpose

This header declares the MediaTek common AFE PCM component and helper APIs for sub-DAI aggregation, control registration, PCM pointer, and PCM allocation.

## Important APIs and Data Structures

- `AFE_PCM_NAME` is the component lookup name `mtk-afe-pcm`.
- `extern const struct snd_soc_component_driver mtk_afe_pcm_platform`.
- Prototypes include `mtk_afe_pcm_pointer()`, `mtk_afe_pcm_new()`, `mtk_afe_combine_sub_dai()`, and `mtk_afe_add_sub_dai_control()`.

## Control Flow

The header has no executable logic; it provides declarations for SoC drivers and other common helpers.

## Dependencies

It forward-declares ASoC and MediaTek AFE structures so consumers can include it with minimal dependencies.

## Integration Points

AFE FE helpers use `AFE_PCM_NAME` to look up the component, while SoC platform drivers register `mtk_afe_pcm_platform`.

## Risks

Changing `AFE_PCM_NAME` breaks component lookup in `mtk_memif_set_rate_substream()`. Prototype drift would break SoC-specific callers.

## Test and Build Signals

Successful compilation of common FE and SoC-specific platform drivers verifies the declarations and component name contract.

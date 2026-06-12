# Research: sources/linux/sound/soc/mediatek/common/mtk-afe-fe-dai.h

## Purpose

This header declares common MediaTek AFE front-end DAI operations and memory-interface helpers used by SoC-specific platform drivers.

## Important APIs and Data Structures

- Declares FE lifecycle functions: startup, shutdown, hw_params, hw_free, prepare, and trigger.
- Declares `extern const struct snd_soc_dai_ops mtk_afe_fe_ops`.
- Declares dynamic IRQ, suspend/resume, memif enable/disable/address/channel/rate/format/pbuf helpers.

## Control Flow

The header has no runtime control flow; it exposes the function contracts implemented in `mtk-afe-fe-dai.c`.

## Dependencies

It forward-declares `struct mtk_base_afe`, `struct mtk_base_afe_memif`, and ASoC types, avoiding heavy includes for consumers.

## Integration Points

SoC AFE drivers include this header to reuse common FE DAI behavior or to call low-level memif programming helpers.

## Risks

Signatures must stay synchronized with implementation and SoC callers. Helpers expect SoC-specific `mtk_base_afe` arrays and register metadata to be initialized.

## Test and Build Signals

Build signals are successful compilation of SoC drivers that use `mtk_afe_fe_ops` and exported helper prototypes without type mismatches.

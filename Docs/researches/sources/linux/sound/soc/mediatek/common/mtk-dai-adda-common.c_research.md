# Research: sources/linux/sound/soc/mediatek/common/mtk-dai-adda-common.c

## Purpose

This file provides shared MediaTek ADDA sample-rate transformation helpers for downlink and uplink paths.

## Important APIs and Data Structures

- `mtk_adda_dl_rate_transform()` maps common playback rates to `MTK_AFE_ADDA_DL_RATE_*` register codes.
- `mtk_adda_ul_rate_transform()` maps supported capture/voice rates to `MTK_AFE_ADDA_UL_RATE_*` register codes.

## Control Flow

Each helper uses a switch on the requested sample rate and returns the matching enum code. Unsupported rates log an informational message and fall back to the 48 kHz code.

## Dependencies

The file depends on `struct mtk_base_afe` for logging through `afe->dev` and on the enum values declared in `mtk-dai-adda-common.h`.

## Integration Points

SoC-specific ADDA DAI drivers call these helpers when programming ADDA sample-rate fields.

## Risks

Unsupported rates do not fail; they silently fall back after logging, which can produce audio at an unexpected rate if callers do not validate beforehand. Downlink and uplink support different rate sets.

## Test and Build Signals

Build signals are exported symbols resolving for ADDA DAI users. Runtime signals are correct register-rate codes and dev_info fallback messages for invalid rates.

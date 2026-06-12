# Research: sources/linux/sound/soc/mediatek/mt8192/mt8192-dai-pcm.c

## Purpose

This file implements the MT8192 modem-style PCM backend DAIs. It defines DAPM mixers and routes between memory interfaces, ADDA/I2S sources, modem endpoints, and the PCM1/PCM2 hardware interfaces, then programs PCM interface registers during `hw_params`.

## Important APIs/Data Structures

The file defines enums for PCM transmit repeat, VBT 16 kHz mode, modem selection, sync type, Bluetooth mic mode, AFIFO source, master/slave clocking, word length, rate mode, data format, BCLK inversion, and enable state. DAPM mixers such as `PCM_1_PB_CH1`, `PCM_1_PB_CH2`, `PCM_2_PB_CH1`, and `PCM_2_PB_CH5` use `SOC_DAPM_SINGLE_AUTODISABLE()` controls to connect input ports to PCM playback paths.

`mtk_dai_pcm_widgets[]` defines playback mixers, `PCM_1_EN` and `PCM_2_EN` supplies, modem inputs, and AFE outputs. `mtk_dai_pcm_routes[]` connects FE memifs and I2S/ADDA paths to PCM playback and capture. `mtk_dai_pcm_driver[]` registers `PCM 1` and `PCM 2`.

## Control Flow

`mtk_dai_pcm_hw_params()` obtains the requested rate, transforms it into a PCM hardware code, checks whether playback or capture widgets are already active, and avoids reprogramming if so. For `MT8192_DAI_PCM_1`, it builds `pcm_con` with non-inverted BCLK, no left-channel repeat, internal modem selection, one-BCK sync, dual-mic TX, AFIFO mode, slave clock mode, rate mode, and PCM mode B, then writes `PCM_INTF_CON1`. For `MT8192_DAI_PCM_2`, it sets the corresponding PCM2 fields, including 32-BCK word length, and writes `PCM2_INTF_CON`.

## Dependencies

The file depends on regmap, ALSA PCM params, shared DAI and register definitions from `mt8192-afe-common.h`, and interconnection constants from `mt8192-interconnection.h`. It also relies on `mt8192_rate_transform()` for PCM-specific rate code conversion.

## Integration Points

`mt8192_dai_pcm_register()` adds the two PCM DAIs plus widgets and routes to the platform's sub-DAI list. The routes integrate PCM endpoints with DL memifs, ADDA uplink channels, I2S inputs, and modem-facing `MD1_TO_AFE`, `MD2_TO_AFE`, `AFE_TO_MD1`, and `AFE_TO_MD2` endpoints.

## Risks

The active-widget guard prevents reprogramming when one direction is already active, so symmetric stream constraints must match actual hardware requirements. PCM1 and PCM2 programming use different register fields; a rate or format assumption mismatch can affect modem interoperability. Some DAPM event handling only logs supply events and does not perform additional validation.

## Test/Build Signals

Build should validate PCM register field macros and DAPM route names. Runtime validation should start playback and capture on both PCM DAIs at 8, 16, 32, and 48 kHz, verify symmetric rate/sample-bit behavior, and confirm modem routes produce period interrupts without invalid DAI warnings.

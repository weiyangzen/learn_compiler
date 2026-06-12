# Research: sources/linux/sound/soc/mediatek/mt8183/mt8183-dai-pcm.c

## Purpose
This file implements the two MT8183 PCM interface DAIs used for modem/Bluetooth-style PCM links. It defines PCM playback/capture widgets, modem-facing DAPM endpoints, fixed PCM mode programming, and DAI registration.

## Important APIs and data structures
The local enums name hardware values for channel repeat, VBT mode, modem selection, sync type, BT mode, AFIFO source, clock mode, word length, PCM rate mode, PCM format, BCLK inversion, and enable state. `mtk_dai_pcm_widgets` defines PCM playback channel mixers, enable supplies for PCM 1 and PCM 2, and modem input/output endpoints. `mtk_dai_pcm_routes` connects DL/ADDA sources to PCM playback and modem endpoints to PCM capture/playback. `mtk_dai_pcm_hw_params()` programs `PCM_INTF_CON1` or `PCM2_INTF_CON` according to the DAI id.

## Control flow
The AFE core calls `mt8183_dai_pcm_register()`, which adds the PCM DAI driver, widgets, and routes to the sub-DAI list. At `hw_params`, the driver computes a rate register value through `mt8183_rate_transform()`. If either playback or capture widget is already active, it returns without reprogramming shared interface registers. Otherwise it writes the register fields for PCM 1 or PCM 2, using slave mode/PCM mode B for PCM 1 and PCM mode B/32-BCK cycles for PCM 2.

## Dependencies
The file depends on `mt8183-afe-common.h`, `mt8183-interconnection.h`, and `mt8183-reg.h`. It uses ASoC DAPM widget lookup helpers and regmap updates. Its routes depend on memif and ADDA widget names from other MT8183 DAI files.

## Integration points
Machine drivers expose no-PCM back-end links named `PCM 1` and `PCM 2`, and hostless routes connect these PCM widgets into speech paths. The AFE core combines this DAI block into the MT8183 AFE component.

## Risks
The skip-if-active logic prevents reprogramming while the paired direction is active, so symmetric rate/sample-bit constraints on the DAI drivers are important. Register programming is fixed to internal modem/AFIFO/slave-mode choices and may not fit board variants needing different modem clocking. String route names must stay aligned with ADDA/memif widgets.

## Test and build signals
Build signals include all PCM register-field macros resolving. Runtime signals include visible `PCM 1` and `PCM 2` DAIs, successful 8/16/32/48 kHz setup, no reconfiguration while duplex is active, and working BT/modem or hostless speech routes through the PCM endpoints.

# Research: sources/linux/sound/soc/intel/avs/boards/dmic.c

## Purpose
Provides the generic AVS machine driver for Intel PCH digital microphone endpoints.

## Important APIs/data structures
Defines two CPU DAI links, `DMIC Pin` and `DMIC WoV Pin`, a single `SoC DMIC` DAPM microphone route, `avs_create_dai_links()`, and `avs_dmic_probe()`. It uses `avs_mach_pdata.codec_name` supplied by board selection for the synthetic `dmic-codec` device.

## Control flow
Probe allocates a card, builds two capture-only no-PCM links, sets card naming, attaches DAPM mic routing, and registers the card. The second link is marked `ignore_suspend` for wake-on-voice use.

## Dependencies
Depends on the generic DMIC codec, ASoC DAI-link macros, and AVS platform data populated by `avs_register_dmic_board()`.

## Integration points
Board selection creates both `dmic-codec` and `avs_dmic` platform devices when NHLT reports PDM endpoints. The AVS DMIC component registered on the parent device supplies CPU DAIs named by this file.

## Risks
The codec name is dynamic; if platform data is missing or stale, DAI-link binding fails. WoV behavior depends on suspend routing and firmware/topology support matching the `DMIC WoV` link.

## Test/build signals
Build requires `SND_SOC_INTEL_AVS_MACH_DMIC` and `SND_SOC_DMIC`. Runtime checks are card registration, capture device enumeration, wake-on-voice link presence, and no DAPM route warnings.

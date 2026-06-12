# Research: sources/linux/sound/soc/codecs/bt-sco.c

## Purpose

`bt-sco.c` is a generic ASoC codec shim for Bluetooth SCO links. It does not control hardware registers; it exposes narrowband and wideband mono PCM DAIs and simple DAPM endpoints so machine drivers can route audio to a Bluetooth controller or module.

## Important APIs/data structures

- DAPM widgets define physical-style `RX` input and `TX` output endpoints plus `BT_SCO_RX` playback AIF and `BT_SCO_TX` capture AIF.
- DAPM routes connect capture from `RX` to `BT_SCO_TX` and playback from `BT_SCO_RX` to `TX`.
- `bt_sco_dai[]` provides two DAIs: `bt-sco-pcm` for 8 kHz mono S16_LE and `bt-sco-pcm-wb` for 8 kHz or 16 kHz mono S16_LE.
- `soc_component_dev_bt_sco` provides static DAPM data and standard component flags.
- Probe registers the component and both DAIs with devm lifetime management.

## Control flow

Platform probe simply calls `devm_snd_soc_register_component()`. There are no runtime callbacks, no controls, and no power sequencing. Once registered, ASoC DAPM and the machine driver handle stream routing through the declared widgets and DAIs.

## Dependencies

The file depends on Linux platform devices, module infrastructure, optional OF matching, and ALSA SoC component/DAI/DAPM APIs.

## Integration points

Platform IDs are `dfbmcs320` and `bt-sco`. OF compatibles are `delta,dfbmcs320` and `linux,bt-sco`. Machine drivers can select either DAI depending on whether the link supports wideband speech.

## Risks

Because the codec is generic and has no hardware callbacks, it cannot validate transport readiness, Bluetooth link state, clocking, or controller configuration. The two DAIs share stream names, so machine-driver routing must choose DAI names carefully. Only mono S16_LE is supported; any hardware requiring packed or multichannel formats needs another layer.

## Test/build signals

Build signals include ASoC and platform driver support. Runtime signals include component registration for both platform ID and OF instantiation, visible DAIs `bt-sco-pcm` and `bt-sco-pcm-wb`, DAPM routes between RX/TX and AIF widgets, and successful narrowband 8 kHz and wideband 16 kHz mono S16_LE stream negotiation.

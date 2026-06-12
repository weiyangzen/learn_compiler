# Research: sources/linux/sound/soc/codecs/cq93vc.c

## Purpose

`cq93vc.c` is a compact ALSA SoC codec driver for the TI DaVinci CQ0093 voice codec. It exposes one DAI named `cq93vc-hifi` for playback and capture at telephony-oriented sample rates, provides simple volume controls, handles stream mute, validates codec clock rates, and powers the voice codec through ASoC bias-level transitions.

## Important APIs and Data Structures

The driver has no private allocation of its own. In `cq93vc_probe()` it obtains `struct davinci_vc *` from `component->dev->platform_data` and initializes the ASoC component regmap with `davinci_vc->regmap`. Register definitions are provided by `<linux/mfd/davinci_voicecodec.h>`.

The ALSA controls are `PGA Capture Volume` on `DAVINCI_VC_REG05` and `Mono DAC Playback Volume` on `DAVINCI_VC_REG09`. `cq93vc_dai` describes a playback and capture interface with one or two channels, rates `8000` and `16000`, and formats unsigned 8-bit and signed 16-bit little-endian. The DAI ops are `cq93vc_mute()` and `cq93vc_set_dai_sysclk()`.

## Control Flow

The platform driver `cq93vc-codec` registers a single ASoC component and DAI in `cq93vc_platform_probe()`. Component probe then binds the codec register map from the DaVinci voice codec MFD/platform data.

During stream configuration, `cq93vc_set_dai_sysclk()` accepts only `22579200`, `27000000`, or `33868800` Hz and rejects anything else with `-EINVAL`. `cq93vc_mute()` writes the `DAVINCI_VC_REG09_MUTE` bit when playback is muted and clears it when unmuted. The `no_capture_mute` flag indicates mute handling is not applied to capture.

Power management is implemented through `cq93vc_set_bias_level()`. `SND_SOC_BIAS_ON` writes `DAVINCI_VC_REG12_POWER_ALL_ON`, while `STANDBY` and `OFF` both force `DAVINCI_VC_REG12_POWER_ALL_OFF`; `PREPARE` is intentionally a no-op.

## Dependencies

This file depends on ASoC component and DAI registration, the platform bus, and the DaVinci voice codec MFD/regmap. It includes SPI and clock headers but the local file does not directly manage a SPI device or clock handle. The platform data must be present and must contain a valid regmap.

## Integration Points

Machine drivers bind to DAI name `cq93vc-hifi` and stream names `Playback` and `Capture`. The component driver provides ALSA mixer controls, regmap access, idle bias behavior, pmdown timing, and endianness metadata. The platform driver name is the primary device binding point: `cq93vc-codec`.

## Risks

`cq93vc_probe()` assumes `component->dev->platform_data` points to a valid `struct davinci_vc`; there is no local null check before dereferencing. Unsupported sysclk values fail early, so board files must pass one of the exact accepted frequencies. Bias transitions are coarse and power everything off in standby, which may be unsuitable for use cases expecting low-power retention. The driver has no custom suspend/resume logic beyond the ASoC bias path.

## Test and Build Signals

Build coverage requires the DaVinci voice codec MFD definitions and ASoC codec support. Runtime validation should confirm that component registration succeeds, the regmap is initialized from platform data, accepted sysclk values return success while invalid values return `-EINVAL`, the mute bit changes in `DAVINCI_VC_REG09`, and bias-level transitions write the expected power register values. Audio smoke tests should cover 8 kHz and 16 kHz playback and capture in both supported sample formats.

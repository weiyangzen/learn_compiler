# Research: sources/linux/sound/soc/img/pistachio-internal-dac.c

## Purpose
This file implements the Pistachio internal DAC as an ASoC codec component. It exposes a stereo playback DAI, DAPM output routes, a playback switch, regulator-controlled power, and runtime PM.

## Important APIs/Data Structures
`struct pistachio_internal_dac` stores the top-level regmap, VDD regulator, and mute state. The DAI supports stereo 8 kHz to 48 kHz playback in S24_LE and S32_LE. The component driver supplies controls, DAPM widgets/routes, regmap initialization, endianness, and PM down time behavior.

## Control Flow
Probe allocates private data, looks up the `img,cr-top` syscon regmap, enables `VDD`, validates regulator voltage as 1.8 V or 3.3 V, programs power selection, powers the DAC off then on, enables runtime PM, and registers the component. Runtime suspend powers off the DAC and disables the regulator; runtime resume enables the regulator and powers the DAC back on.

## Dependencies
The driver depends on syscon regmap, regulator framework, runtime PM, ASoC codec/component registration, and compatible `img,pistachio-internal-dac`.

## Integration Points
Machine drivers connect to DAI `pistachio_internal_dac`. DT must provide `img,cr-top` and `VDD-supply`. DAPM exposes `DAC`, `AOUTL`, and `AOUTR` routes.

## Risks
Only exactly 1.8 V and 3.3 V regulator voltages are accepted. GTI writes use a write-enable pulse through a shared top-level register, so sequencing must remain intact. Runtime PM disables the regulator, so consumers must tolerate resume latency and reinitialization.

## Test/Build Signals
Build is controlled by `CONFIG_SND_SOC_IMG_PISTACHIO_INTERNAL_DAC`. Runtime checks should verify regulator voltage handling, component registration, DAPM route visibility, playback switch behavior, and power off/on during runtime PM.

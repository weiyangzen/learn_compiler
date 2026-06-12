# Research: sources/linux/sound/soc/uniphier/evea.c

## Purpose

`evea.c` implements the Socionext UniPhier EVEA ADC/DAC codec driver. It registers codec DAIs for line input/output, headphone, and line-out paths, exposes mixer/DAPM controls, manages EVEA clocks and resets, and programs analog power/mute registers through regmap.

## Important APIs/Data Structures

- `struct evea_priv` stores `evea` and `exiv` clocks, three reset controls, the regmap, and software switch states for line input, line output, and headphone output.
- `evea_widgets[]` and `evea_routes[]` describe DAPM ADC, DAC, mux, input, and output topology.
- `evea_controls[]` exposes `Line Capture Switch`, `Line Playback Switch`, and `Headphone Playback Switch`.
- `soc_codec_evea` is the component driver with probe/suspend/resume, DAPM widgets/routes, controls, and codec flags.
- `soc_dai_evea[]` registers three DAIs: line1 full duplex, headphone playback, and line-out playback.

## Control Flow

Platform probe allocates private data, gets clocks/resets, maps MMIO, creates a regmap, enables clocks, deasserts resets in the required order, then registers the ASoC component and DAIs. The ADAMV reset is acquired only after EXIV reset is deasserted because the code notes that ADAMV can hang if EXIV reset is asserted.

Codec probe initializes all software switches to enabled, powers the analog block, and applies switch-dependent register updates. Mixer control writes update only the relevant path. Suspend powers outputs down, asserts resets, and disables clocks; resume reenables clocks, deasserts resets, then reapplies power and switch state. Remove mirrors the suspend-style shutdown.

## Dependencies

The driver depends on Linux clock, reset, regmap-mmio, platform-resource, OF match, and ALSA SoC component/DAPM/control APIs. It uses register offsets and masks defined locally rather than `aio-reg.h`.

## Integration Points

Device-tree matching uses `socionext,uniphier-evea`. The AIO platform data in other UniPhier files exposes line/headphone-oriented stream names; machine routing can connect those CPU DAIs to EVEA codec DAIs. DAPM routes expose physical pins such as `LIN1_LP`, `HP1_L`, and `LO2_L`.

## Risks

Clock/reset sequencing is hardware-sensitive, especially the EXIV/ADAMV relationship. The switch state is software-cached and reprogrammed on resume; missed updates could leave analog paths muted or powered incorrectly. The driver uses `REGCACHE_NONE`, so suspend/resume must explicitly restore required state. Control setters trust boolean-style values provided by ALSA controls.

## Test/Build Signals

Build signals include `CONFIG_SND_SOC_UNIPHIER` coverage and successful regmap/ASoC registration. Runtime validation includes successful probe with required `evea`/`exiv` clocks and `evea`/`exiv`/`adamv` resets, visible DAPM widgets and controls, 48 kHz S32_LE playback/capture on the DAIs, clean suspend/resume, and no reset/clock leak on probe failure paths.

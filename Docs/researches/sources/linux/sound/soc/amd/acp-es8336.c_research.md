# Research: sources/linux/sound/soc/amd/acp-es8336.c

## Purpose
This file implements an AMD Stoney/Jadeite ASoC machine driver for ES8316/ES8336-style codec systems connected to AMD ACP I2S.

## Important APIs and Data Structures
- `st_es8336_init()` configures jack detection and codec PLL/sysclk setup for the ES8316 codec DAI.
- `st_es8336_codec_startup()` constrains playback/capture to supported rates and stereo channel counts.
- `st_dai_es8336[]` defines the single ACP CPU DAI to codec DAI link.
- `st_widgets`, `st_audio_route`, and `st_mc_controls` describe DAPM endpoints, routes, and user controls.
- `acpi_es8336_gpios[]`, `pa_enable_gpio`, and `sof_es8316_speaker_power_event()` manage speaker amplifier GPIO power.
- `st_es8336_quirk_table[]` and `st_es8336_quirk_cb()` carry DMI-based machine quirks.

## Control Flow
Probe applies DMI quirks, sets up ACPI GPIO mapping for the amplifier enable line, stores the platform device as the card parent, and registers `st_card`. During late probe it resolves the codec device and speaker-amplifier GPIO. Link init configures jack handling and codec clocking. Stream startup applies rate/channel constraints. DAPM speaker power events toggle the amplifier GPIO.

## Dependencies
The driver depends on ASoC core, ACPI GPIO mapping, DMI matching, I2C codec support, `SND_SOC_ES8316`, and AMD ACP legacy platform support selected by Kconfig.

## Integration Points
The ACPI match table binds the platform machine driver. The DAI link connects AMD ACP DesignWare I2S to the ES8316 codec DAI and the legacy `acp_audio_dma.0` platform component. The DAPM speaker widget integrates the board amplifier GPIO into audio power sequencing.

## Risks
Board quirks are DMI-string based. The amplifier GPIO is obtained late and must exist for speaker power sequencing; missing mapping can lead to silent speaker output. The driver name and comments reference ES8336 while the selected codec driver and DAI are ES8316, so maintainers must track codec compatibility carefully.

## Test and Build Signals
Build requires `CONFIG_SND_SOC_AMD_ST_ES8336_MACH`, ACPI, I2C, and ES8316 codec support. Runtime signals include successful card registration, jack reporting, constrained stream startup, speaker GPIO toggling on DAPM events, and working playback/capture on Jadeite systems.

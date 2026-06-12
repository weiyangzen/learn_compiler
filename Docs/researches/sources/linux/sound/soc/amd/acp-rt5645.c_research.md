# Research: sources/linux/sound/soc/amd/acp-rt5645.c

## Purpose
This file implements an AMD Carrizo ASoC machine driver for systems using an RT5645 codec on an ACP I2S link.

## Important APIs and Data Structures
- `cz_aif1_hw_params()` programs RT5645 PLL and system clock based on the stream rate and platform clock.
- `cz_init()` initializes headset jack reporting and codec jack-detect support.
- `cz_aif1_ops` attaches hardware-parameter programming to the main codec link.
- `cz_dai_rt5650[]` defines ACP CPU, RT5645 codec, and platform DAI links.
- `cz_widgets`, `cz_audio_route`, `cz_mc_controls`, and `cz_card` describe the ASoC card topology and controls.
- `cz_probe()` registers the card for ACPI-matched platforms.

## Control Flow
The platform driver matches ACPI ID `AMDI1002`. Probe sets the card device and registers the card. At link init, the driver creates jack reporting for headphone and microphone events. During `hw_params`, the codec PLL derives from the bit clock and the codec sysclk is configured for the selected stream rate. ALSA DAPM manages speaker/headphone/mic routes.

## Dependencies
The driver depends on ASoC, RT5645 codec support, I2C, ACP CPU/platform DAIs, and ACPI platform matching.

## Integration Points
It connects AMD ACP DesignWare I2S CPU DAIs to the `rt5645-aif1` codec DAI and the legacy ACP DMA platform. It exposes standard ASoC jack, DAPM, and mixer controls to userspace.

## Risks
Clock programming is codec-specific and assumes the platform clock value defined in the file. The driver is tailored to one ACPI machine ID and RT5645 routing; other RT5645 boards may require different DAPM routes or clock sources.

## Test and Build Signals
Build requires `CONFIG_SND_SOC_AMD_CZ_RT5645_MACH` and RT5645 codec support. Runtime signals include card registration on `AMDI1002`, jack event reporting, successful PLL/sysclk setup during playback/capture, and working routed endpoints.

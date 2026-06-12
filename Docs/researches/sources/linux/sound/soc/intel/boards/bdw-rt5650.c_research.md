# Research: sources/linux/sound/soc/intel/boards/bdw-rt5650.c

## Purpose
This is the Broadwell machine driver for systems using the Realtek RT5650/RT5645-compatible codec. It defines the ASoC card topology, DPCM front end, SSP0 codec back end, clock setup, TDM slot setup, and jack detection.

## Important APIs/Data Structures
- `struct bdw_rt5650_priv` stores the codec component pointer and a headphone-enable GPIO field.
- DAPM widgets/routes model speakers, headphone, headset mic, and two DMIC pairs.
- `bdw_rt5650_dais` contains one dynamic FE link (`System PCM`) and one BE link (`Codec`) using CPU `ssp0-port`, platform `haswell-pcm-audio`, and codec `i2c-10EC5650:00` / `rt5645-aif1`.
- `bdw_rt5650_card` is the registered `snd_soc_card`.

## Control Flow
`bdw_rt5650_probe()` allocates private data, updates DAI link platform names from `snd_soc_acpi_mach`, selects SOF or legacy card naming, stores card driver data, and registers the card. During BE initialization, `bdw_rt5650_init()` enables RT5645 ASRC sources, configures 4-slot 24-bit TDM, creates headphone and mic jacks, and hands them to `rt5645_set_jack_detect()`. Runtime `hw_params` configures codec PLL/sysclk.

## Dependencies
The file depends on ASoC core, PCM params, jack APIs, ACPI machine data, and `../../codecs/rt5645.h`. Kconfig selects `SND_SOC_RT5645` and constrains I2C/LPSS availability.

## Integration Points
The platform driver name is `bdw-rt5650`, matching its module alias. ACPI machine data can override the platform component name, and `snd_soc_acpi_sof_parent()` changes the exposed card/driver name for SOF-backed systems.

## Risks
The DAI link hardcodes codec ACPI name `i2c-10EC5650:00`; systems using a different ACPI instance rely on external match data to instantiate the platform correctly. The FE capture channel constraint allows two or four channels, while the BE fixup forces the BE to 48 kHz and two to four channels, so UCM/topology must match those assumptions.

## Test/Build Signals
Build requires the RT5645 codec symbols and ASoC DPCM APIs. Runtime signals include successful card registration, no errors from `snd_soc_fixup_dai_links_platform_name()`, successful PLL/sysclk setup, and working jack events from `rt5645_set_jack_detect()`.

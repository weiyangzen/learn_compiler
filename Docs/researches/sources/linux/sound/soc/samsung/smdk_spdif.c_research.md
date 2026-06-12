# Research: sources/linux/sound/soc/samsung/smdk_spdif.c

## Purpose
This legacy machine driver creates an SMDK S/PDIF sound card using the Samsung S/PDIF CPU DAI and a generic `spdif-dit` codec. It also manually configures the board audio clock hierarchy and rates.

## Important APIs/data structures
The key functions are `set_audio_clock_heirachy`, `set_audio_clock_rate`, and `smdk_hw_params`. A single DAI link connects `samsung-spdif` to `spdif-dit`. Global platform-device pointers track the manually allocated DIT and `soc-audio` devices.

## Control flow
Module init allocates/adds the `spdif-dit` device, allocates/adds a `soc-audio` device carrying the `smdk` card as driver data, then sets clock parent hierarchy from EPLL to audio to S/PDIF clocks. `hw_params` chooses an EPLL rate for 44.1 kHz or 32/48/96 kHz families, sets a 512fs S/PDIF clock, and calls the CPU DAI `set_sysclk` with internal MCLK. Module exit unregisters both platform devices.

## Dependencies
Dependencies include legacy platform clock names (`fout_epll`, `mout_epll`, `sclk_audio`, `sclk_spdif`), ASoC, `spdif.h` clock IDs, the Samsung S/PDIF controller driver, and the generic DIT codec.

## Integration points
This is not OF-driven. It registers a card named `SMDK-S/PDIF` with CPU/platform `samsung-spdif` and codec `spdif-dit`.

## Risks
Clock lookup uses global names and returns `-EINVAL`/`-ENOENT` rather than probe deferral. The code ignores return values from `clk_set_parent`/`clk_set_rate`. Manual platform-device creation is legacy and sensitive to module load ordering.

## Test/build signals
Build requires `CONFIG_SND_SOC_SAMSUNG_SMDK_SPDIF`, Samsung S/PDIF, and `SND_SOC_SPDIF`. Runtime signals include module init success, clock hierarchy availability, card registration, and playback at supported 32/44.1/48/96 kHz rates.

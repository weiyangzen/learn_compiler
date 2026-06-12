# Research: sources/linux/sound/soc/intel/boards/bytcht_es8316.c

## Purpose
This Baytrail/Cherrytrail machine driver supports Everest ES8316 codecs. It handles board-specific microphone routing, SSP0 versus SSP2 transport, mono/stereo speaker metadata, jack detect inversion, speaker-enable GPIO control, MCLK setup, suspend/resume jack handling, and ES83xx DSM-provided quirks.

## Important APIs/Data Structures
- `struct byt_cht_es8316_private` stores MCLK, jack state, speaker GPIO, codec device reference, and speaker power state.
- Quirk bits encode internal mic map, `BYT_CHT_ES8316_SSP0`, `BYT_CHT_ES8316_MONO_SPEAKER`, and `BYT_CHT_ES8316_JD_INVERTED`.
- DAPM routes are split into common audio routes, mic maps, and SSP0/SSP2 maps.
- `byt_cht_es8316_dais` contains two SST FEs and one codec BE whose CPU DAI may be rewritten to `ssp0-port`.

## Control Flow
Probe allocates private data, rewrites the codec component name from ACPI, gets the physical codec device, fixes platform names, reads ES83xx DSM data, selects quirks from DMI/DSM/defaults/override, adjusts CPU DAI for SSP0, gets `pmc_plt_clk_3`, optionally adds a software node for inverted jack detect, gets speaker-enable GPIO, builds card components/long-name strings, applies SOF naming and PM ops, and registers the card. BE init adds mic and SSP routes, resets and sets MCLK to 19.2 MHz, sets codec sysclk, creates a headset jack, maps button 0 to play/pause, and enables codec jack detection. Suspend/resume disables/re-enables jack detect and restores speaker GPIO state after buggy ACPI methods.

## Dependencies
The driver depends on ACPI, DMI, GPIO, clocks, input key codes, ES83xx DSM helpers, ASoC core, SST Atom controls, and Intel SoC quirk helpers.

## Integration Points
It integrates with codec ACPI IDs via `mach->id`, with ES83xx DSM methods through `es83xx_dsm*()`, and with userspace through `card.components` strings such as `cfg-spk:* cfg-mic:*`. SOF-backed systems receive SOF card/driver names and PM ops.

## Risks
Global `quirk` and static DAI-link mutation mean only one card instance is expected. Incorrect DSM/DMI data changes mic routing, bit depth, jack polarity, and SSP selection. Speaker GPIO is acquired from the codec device with non-exclusive flags to work around shared/broken ACPI behavior. The local source shows likely syntax/build issues: a duplicated `if (!ret)` in clock setup and a duplicated `.num_dapm_widgets` assignment in the card initializer.

## Test/Build Signals
Compile should validate the apparent duplicated statement/card-field anomalies, ES83xx DSM references, and software-node APIs. Runtime signals include DSM dump logs, quirk logs, correct `components` string, successful MCLK enable/rate set, working speaker GPIO DAPM events, headset button events, and suspend/resume restoring jack and speaker state.

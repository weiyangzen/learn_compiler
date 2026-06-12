# Research: sources/linux/sound/soc/intel/boards/bytcr_wm5102.c

## Purpose
This Baytrail/Cherrytrail machine driver supports WM5102/Arizona codec systems. It configures input/output maps, SSP0 or SSP2 transport, MCLK frequency, FLL1/sysclk, speaker VDD GPIO power, headset/lineout jack reporting, and component metadata.

## Important APIs/Data Structures
- `struct byt_wm5102_private` stores jack state, MCLK, speaker VDD GPIO, and selected MCLK frequency.
- Quirk fields encode internal/headset mic map, speaker output map, SSP2 use, and 19.2 MHz MCLK.
- DAPM route maps are split into common audio, SSP0/SSP2, speaker output, and mic input maps.
- `byt_wm5102_dais` provides two SST FEs and a mutable BE using codec component `wm5102-codec` / `wm5102-aif1`.

## Control Flow
Probe gets `pmc_plt_clk_3`, locates the SPI codec/MFD device or falls back to `spi-wm5102`, obtains the `wlf,spkvdd-ena` GPIO, applies Cherrytrail and module quirks, logs quirks, builds component metadata, fixes platform names, optionally rewrites the CPU DAI to `ssp2-port`, applies SOF naming/PM ops, and registers the card. BE init adds controls and quirk-selected routes, sets MCLK rate, creates a multi-button headset/lineout jack, and attaches it to the codec. The DAPM platform-clock supply enables MCLK, configures FLL1/sysclk for 48 kHz, and disables FLL/MCLK when off.

## Dependencies
The driver depends on ACPI, clocks, SPI bus device lookup, GPIO, Arizona/WM5102 codec APIs, ASoC core, and SST Atom controls.

## Integration Points
It integrates with the WM5102 MFD child codec rather than rewriting an I2C codec name. The speaker VDD GPIO lookup is registered by Arizona SPI code, so missing lookup maps may defer probe. Userspace receives `cfg-spk`, `cfg-intmic`, and `cfg-hsmic` component metadata.

## Risks
The code mutates static DAI-link state and global quirk state, so it is single-card oriented. Probe manually owns `spkvdd_en_gpio` and releases it on remove/failure. The local source shows likely syntax/build issues: an extra `};` after `byt_wm5102_audio_map` and a duplicated `static struct snd_soc_dai_link byt_wm5102_dais[] = {` line.

## Test/Build Signals
Compile should validate the apparent extra brace and duplicate declaration. Runtime signals include successful SPI codec lookup, speaker VDD GPIO acquisition, FLL/sysclk programming, correct SSP0 S16_LE or SSP2 S24_LE fixup, and headset/lineout jack reports.

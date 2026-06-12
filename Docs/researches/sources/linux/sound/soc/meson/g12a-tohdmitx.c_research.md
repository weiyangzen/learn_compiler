# Research: sources/linux/sound/soc/meson/g12a-tohdmitx.c

## Purpose
Implements the G12A HDMI transmitter audio glue codec. It selects I2S and SPDIF sources, synchronizes matching clock/data fields, and exposes codec-to-codec DAI endpoints for HDMI audio routing.

## Important APIs/data structures
Important elements are DAPM mux controls for I2S/SPDIF source selection, `g12a_tohdmitx_dai_drv[]`, component driver routes, and a simple 32-bit MMIO regmap. DAI IDs come from `meson-g12a-tohdmitx.h`.

## Control flow
Mux put callbacks validate enum indexes, detect changes, force a temporary DAPM disconnect, update source and clock select fields in `TOHDMITX_CTRL0`, and restore power. Probe resets the block, maps registers, creates regmap, and registers seven DAIs: three I2S inputs, one I2S output, two SPDIF inputs, and one SPDIF output.

## Dependencies
Depends on ASoC, regmap, reset control, `meson-codec-glue`, PCM parameter definitions, and Meson DT binding constants.

## Integration points
Used by sound cards through DAPM routes from `I2S IN A/B/C Playback` or `SPDIF IN A/B Playback` to output capture endpoints. Input DAI ops store incoming stream format/params; output startup copies those into codec-to-codec link params.

## Risks
I2S and SPDIF share a single enable bit via separate DAPM switches, so route sequencing matters. Only listed PCM formats/rates are accepted, and clock select fields must remain synchronized with source fields.

## Test/build signals
Build validates glue helper exports and binding IDs. Runtime signals include HDMI I2S/SPDIF source mux controls, DAPM route power, and playback over HDMI at supported formats.

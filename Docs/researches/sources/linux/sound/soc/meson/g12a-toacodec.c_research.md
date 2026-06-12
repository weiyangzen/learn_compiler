# Research: sources/linux/sound/soc/meson/g12a-toacodec.c

## Purpose
Implements the G12A/SM1 audio glue codec that routes selected I2S/TDM input into the internal analog codec path. It aligns data, LRCLK, BCLK, MCLK selection, lane selection, and output enable.

## Important APIs/data structures
Key state is `struct g12a_toacodec` with regmap fields for data, LRCLK, and BCLK selection. `g12a_toacodec_match_data` carries SoC-specific component and bitfield locations. DAI drivers expose three playback inputs and one capture-style output for codec-to-codec links.

## Control flow
The DAPM mux put callback validates the selected I2S source, temporarily disconnects the mux, writes data/LRCLK/BCLK fields together, updates MCLK selection, and reconnects. Input `hw_params()` stores stream parameters through `meson_codec_glue` and caps output channels to stereo. Probe resets hardware, maps registers, allocates fields, and registers the component.

## Dependencies
Depends on regmap fields, reset control, ASoC DAPM, DT bindings for DAI IDs, local `axg-tdm.h`, and `meson-codec-glue`.

## Integration points
OF compatibles select G12A or SM1 bit layouts. DAPM routes connect `IN A/B/C Playback` through `SRC` and `OUT EN` to `OUT Capture`; machine drivers use codec-to-codec links.

## Risks
The MCLK-source assumption is explicitly called out as a FIXME and can be wrong if clock routing diverges from interface index. Bitfield differences between G12A and SM1 are high-risk.

## Test/build signals
Build needs Meson codec glue and DT binding headers. Runtime validation is mux switching, lane selection control, stereo output negotiation, and successful internal DAC playback routing.

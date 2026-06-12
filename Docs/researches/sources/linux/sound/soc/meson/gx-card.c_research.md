# Research: sources/linux/sound/soc/meson/gx-card.c

## Purpose
Provides the Amlogic GX machine driver that parses sound-card child nodes into frontend/backend DAI links and applies GX-specific AIU link handling.

## Important APIs/data structures
`gx_dai_link_i2s_data` stores `mclk_fs` for I2S backends. `codec_params` supplies default codec-to-codec parameters for codec-control links. The file supplies a `meson_card_match_data` with `gx_card_add_link`.

## Control flow
Each child link allocates a CPU component and parses its DAI. Links whose CPU DAI name contains `FIFO` become dynamic frontends. Other links become backends; AIU codec-control links receive c2c params, while I2S encoder links parse `mclk-fs`, DAI format, and install `hw_params()` sysclk handling.

## Dependencies
Depends on `meson-card.h`, ASoC card/link helpers, OF matching, and the AIU-compatible CPU DAI naming convention.

## Integration points
The platform driver matches `amlogic,gx-sound-card` and delegates common probe/remove to `meson_card_probe()`/`meson_card_remove()`. It integrates with Meson card utils for DAI parsing, FE/BE setup, and I2S sysclk.

## Risks
CPU role detection uses string matching on DAI names, so provider renames can break topology. Missing child codec nodes or bad `mclk-fs` values surface during card registration or stream setup.

## Test/build signals
Build requires Meson card utilities. Runtime checks are successful DT parsing, FE/BE link creation, and I2S backend playback with codec clocks set from `mclk-fs`.

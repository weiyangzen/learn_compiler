# Research: sources/linux/sound/soc/meson/axg-card.c

## Purpose
This file implements the AXG-family Meson machine-card parser. It creates ASoC FE and BE links from device tree, handles TDM slot/mask parsing, configures codec and CPU TDM slots, adds TDM loopback links, and delegates common card probing/removal to Meson card utilities.

## Important APIs and Data Structures
`struct axg_dai_link_tdm_mask` stores one codec's TX/RX masks. `struct axg_dai_link_tdm_data` stores MCLK ratio, slot count/width, CPU TX/RX lane masks, and codec masks for a BE link. `codec_params` provides default codec-to-codec parameters.

Important functions include `axg_card_add_link()`, `axg_card_parse_tdm()`, `axg_card_parse_cpu_tdm_slots()`, `axg_card_parse_codecs_masks()`, `axg_card_tdm_dai_init()`, `axg_card_tdm_dai_lb_init()`, `axg_card_add_tdm_loopback()`, and `axg_card_tdm_be_hw_params()`.

## Control Flow
The platform driver matches `amlogic,axg-sound-card` and calls `meson_card_probe()` with match data pointing to `axg_card_add_link()`. For each DT link, the code parses the CPU DAI. FRDDR nodes become playback front ends, TODDR nodes become capture front ends, and other nodes become back ends.

For TDM interface back ends, parsing allocates per-link data, records DAI format and MCLK ratio, reads per-lane CPU TX/RX masks, determines slot count/width, reads codec masks from child nodes, and adds a capture-only loopback link if playback slots exist. DAI init programs codec TDM slots and calls `axg_tdm_set_tdm_slots()` on the CPU DAI. BE hw_params sets sysclk through `meson_card_i2s_set_sysclk()`.

## Dependencies
The file depends on ASoC card/DAI APIs, OF helpers, `axg-tdm.h`, and common Meson card helpers from `meson-card.h`. It recognizes CPU nodes by compatible strings using `DT_PREFIX`.

## Integration Points
It integrates AXG FIFO front ends, TDM interfaces, TDM formatters, codec-control glue nodes, and external codecs into one sound card. It calls `axg_tdm_set_tdm_slots()` implemented in `axg-tdm-interface.c` and uses common Meson card helpers for FE/BE setup and DAI parsing.

## Risks
TDM masks are parsed per lane and per codec; incorrect DT masks can silently reduce playback/capture direction or fail with no CPU slots. Loopback link insertion reallocates the card link array and increments the parse index, so link-data ownership and OF node references must stay balanced. Slot count defaults to the highest mask bit but rejects counts above 32 or too small for masks.

## Test and Build Signals
Build signals include `SND_MESON_AXG_SOUND_CARD` compiling with TDM and card utilities. Runtime signals include card probe from `amlogic,axg-sound-card`, FE links for FRDDR/TODDR, BE links for TDM and codec nodes, correctly programmed codec/CPU TDM slots, optional loopback capture links, and sysclk rates matching `mclk-fs`.

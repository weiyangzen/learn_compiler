# Research: sources/linux/sound/soc/meson/meson-card-utils.c

## Purpose
Implements common Meson ASoC machine-card helpers for link allocation, DAI parsing, DAI format derivation, frontend/backend setup, optional DT parsing, card registration, and cleanup.

## Important APIs/data structures
Exports `meson_card_i2s_set_sysclk`, `meson_card_reallocate_links`, `meson_card_parse_dai`, `meson_card_parse_daifmt`, `meson_card_set_be_link`, `meson_card_set_fe_link`, `meson_card_probe`, and `meson_card_remove`. It operates on `struct meson_card` from `meson-card.h`.

## Control flow
Probe allocates private state, parses `model`, optional routing/widgets, calls the matched `add_link()` callback for each child, parses aux devices, and registers the card. On errors or remove it releases OF references and allocated link arrays. FE links are dynamic dummy-codec DPCM links; BE links parse codec children.

## Dependencies
Depends on ASoC OF helpers, managed allocation, OF node reference ownership, and driver-provided `meson_card_match_data`.

## Integration points
Used by Meson machine drivers such as GX cards. It centralizes sysclk programming for codec and CPU DAIs and supports card-level `audio-routing`, `audio-widgets`, and `audio-aux-devs`.

## Risks
`krealloc()` failure handling can discard the old pointer if not reasoned about carefully. Link cleanup must match every OF reference acquired during parsing. Master-clock phandle interpretation affects all DAI formats.

## Test/build signals
Build confirms exported helper declarations match `meson-card.h`. Runtime signals include card DT parsing, link count matching child nodes, clean remove, and successful DPCM FE/BE stream startup.

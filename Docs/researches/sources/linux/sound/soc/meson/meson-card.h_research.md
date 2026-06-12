# Research: sources/linux/sound/soc/meson/meson-card.h

## Purpose
Declares the shared interface between Meson machine drivers and the common Meson sound-card utility implementation.

## Important APIs/data structures
Defines `DT_PREFIX`, `struct meson_card_match_data` with an `add_link` callback, and `struct meson_card` containing match data, embedded `snd_soc_card`, and per-link private data. It declares DAI format, sysclk, link allocation, DAI parsing, FE/BE setup, probe, and remove helpers.

## Control flow
This header has no runtime flow itself. Its callback contract lets a machine driver specialize link classification while common probe code performs card registration and cleanup.

## Dependencies
Uses forward declarations for OF nodes, platform devices, ASoC card/link types, and PCM parameter types to keep include cost low.

## Integration points
Included by `gx-card.c` and `meson-card-utils.c`; other Meson card drivers can reuse the same contract. `link_data` lets machine-specific parsers attach per-link state later consumed by stream ops.

## Risks
The `add_link` callback receives a mutable index pointer, so callers must keep card link allocation and index increments consistent. ABI is internal to kernel objects but exported symbols depend on declarations remaining synchronized.

## Test/build signals
Build failures will show missing ASoC type declarations or signature drift against `meson-card-utils.c`. Runtime validation is indirect through all Meson card probes.

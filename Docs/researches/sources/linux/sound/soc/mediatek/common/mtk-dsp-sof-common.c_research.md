# Research: sources/linux/sound/soc/mediatek/common/mtk-dsp-sof-common.c

## Purpose

This file provides common MediaTek sound-card helpers for integrating SOF DSP topologies with normal ASoC DAI links, including BE fixup forwarding, topology route insertion, and DT-selected DAI-link filtering.

## Important APIs and Data Structures

- `mtk_sof_dai_link_fixup()` forwards normal-link BE fixups to active SOF topology BEs.
- `mtk_sof_card_probe()` initializes SOF card state and stream names.
- `mtk_sof_card_late_probe()` detects the SOF component, rewrites BE fixups, backs up originals, adds DAPM routes to SOF DMA widgets, and installs SOF component fixups.
- `mtk_sof_dailink_parse_of()` selects a subset of predefined DAI links from DT.

## Control Flow

Probe prepares card data before registration. Late probe searches registered runtimes for `sof-audio-component`; if present, it records existing BE fixups, replaces no-PCM link fixups with a checker, walks configured SOF stream mappings, adds DAPM routes between existing DAI widgets and SOF DMA endpoints, and connects SOF BE fixup callbacks.

## Dependencies

It depends on ASoC card/runtime/DPCM/DAPM APIs and on `struct mtk_soc_card_data` containing valid `mtk_sof_priv` stream mappings.

## Integration Points

MediaTek machine drivers with ADSP/SOF support install these helpers through the common sound-card probe path, enabling the same card descriptions to work with SOF topologies.

## Risks

The logic relies on exact DAI-link names and `sof-audio-component` lookup. BE fixup replacement is invasive and must preserve original callbacks. Missing widgets or stream-direction mismatches can leave routes incomplete.

## Test and Build Signals

Runtime signals include the card name being prefixed with `sof-`, SOF component detection, dynamically added DAPM routes, and successful hw_params fixups for topology-backed BEs.

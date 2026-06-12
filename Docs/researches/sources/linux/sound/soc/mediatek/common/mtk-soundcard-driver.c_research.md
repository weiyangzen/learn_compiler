# Research: sources/linux/sound/soc/mediatek/common/mtk-soundcard-driver.c

## Purpose

This file implements common MediaTek machine-card probe and DAI-link parsing helpers, including codec/DAI format discovery from DT, PCM constraint startup ops, optional accdet lookup, platform/ADSP routing, SOF integration, and legacy probe fallback.

## Important APIs and Data Structures

- Exported helpers: `parse_dai_link_info()`, `clean_card_reference()`, `mtk_soundcard_startup()`, and `mtk_soundcard_common_probe()`.
- Exported ops: `mtk_soundcard_common_playback_ops` and `mtk_soundcard_common_capture_ops`.
- It operates on `struct mtk_soundcard_pdata`, `mtk_platform_card_data`, and `mtk_soc_card_data` from shared machine-card headers.

## Control Flow

Common probe obtains match data, initializes card name/routing, allocates card private data and jack storage, optionally finds accdet, parses platform and ADSP phandles, optionally filters SOF DAI links, assigns platform nodes to normal or AFE_SOF links, parses child DAI-link codec and format data for non-legacy DTs, calls machine-specific `soc_probe()`, registers the card, then releases codec references. Startup ops apply rate/channel constraint lists from card data.

## Dependencies

It depends on OF properties such as `model`, `audio-routing`, `mediatek,platform`, `mediatek,adsp`, `mediatek,accdet`, child `link-name`, child `codec`, and `mediatek,clk-provider`.

## Integration Points

MediaTek machine drivers can use this as their platform driver's probe to avoid duplicating common DT parsing, SOF setup, and card registration.

## Risks

Legacy mode requires a machine-specific `soc_probe()`. The function mutates static card DAI links and restores them only on selected errors. Codec references must be cleaned after registration. Link names in DT must match predefined DAI-link names exactly.

## Test and Build Signals

Runtime signals include successful DT routing parse, card registration, expected platform node assignment to AFE or ADSP, ALSA PCM constraints taking effect, and no `Cannot parse mediatek,dai-link` or codec DAI lookup errors.

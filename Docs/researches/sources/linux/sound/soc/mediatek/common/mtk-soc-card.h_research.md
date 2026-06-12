# Research: sources/linux/sound/soc/mediatek/common/mtk-soc-card.h

## Purpose

This header defines the shared per-card private data used by MediaTek common sound-card and SOF integration code.

## Important APIs and Data Structures

- `struct mtk_soc_card_data` contains `sof_priv`, the `sof_dai_link_list`, platform card data, optional accdet component, and machine-private data.
- It forward-declares `struct mtk_platform_card_data` and `struct mtk_sof_priv`.

## Control Flow

The header has no runtime logic; fields are populated during common sound-card probe and consumed by startup, SOF, and machine-specific callbacks.

## Dependencies

Consumers need ASoC component and list definitions from surrounding includes. The structure references SOF and platform-card types defined elsewhere.

## Integration Points

`mtk-soundcard-driver.c` allocates this object as card driver data, while SOF helpers and PCM constraint helpers read it.

## Risks

The structure is a shared contract across multiple machine drivers; changing field names or meanings can break common helpers. `sof_dai_link_list` must be initialized before list use.

## Test and Build Signals

Build signals are successful compilation of MediaTek common sound-card and SOF helpers. Runtime signals are correct card driver data lookup during startup and SOF late probe.

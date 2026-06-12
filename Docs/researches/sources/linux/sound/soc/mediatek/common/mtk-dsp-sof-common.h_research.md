# Research: sources/linux/sound/soc/mediatek/common/mtk-dsp-sof-common.h

## Purpose

This header declares MediaTek SOF integration data structures and helper functions for machine drivers.

## Important APIs and Data Structures

- `struct sof_conn_stream` maps a normal link, SOF link, SOF DMA widget, and stream direction.
- `struct mtk_dai_link` stores a backed-up BE fixup callback and list node.
- `struct mtk_sof_priv` contains connection mappings and an optional SOF fixup callback.
- Helper prototypes cover DAI-link fixup, card probe, late probe, and DT DAI-link parsing.

## Control Flow

The header itself has no execution; it defines the contracts consumed by `mtk-dsp-sof-common.c` and machine-card data.

## Dependencies

It includes `<sound/soc.h>` for ASoC types and list-head availability through kernel headers.

## Integration Points

Machine drivers place `mtk_sof_priv` in `mtk_soundcard_pdata`, and common sound-card code calls these helpers when an ADSP node is present.

## Risks

Name-based mappings must stay synchronized with card DAI links and SOF topology link names. Optional callbacks must tolerate being absent.

## Test and Build Signals

Successful builds of SOF-capable MediaTek machine drivers and runtime SOF route/fixup behavior validate this header.

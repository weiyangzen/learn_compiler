# Research: sources/linux/include/sound/initval.h

## Purpose
This header provides common default module-parameter initializer macros for ALSA sound-card drivers and optional legacy resource probing helpers for IO ports, IRQs, and DMA channels.

## Important APIs/Data Structures
Important macros include `SNDRV_AUTO_PORT`, `SNDRV_AUTO_IRQ`, `SNDRV_AUTO_DMA`, `SNDRV_AUTO_DMA_SIZE`, single-card defaults like `SNDRV_DEFAULT_IDX1`, and multi-card array defaults like `SNDRV_DEFAULT_IDX`, `SNDRV_DEFAULT_ENABLE`, `SNDRV_DEFAULT_PORT`, `SNDRV_DEFAULT_IRQ`, and `SNDRV_DEFAULT_DMA`. Optional helpers are `snd_legacy_find_free_ioport`, `snd_legacy_find_free_irq`, and `snd_legacy_find_free_dma`, enabled only by local preprocessor symbols.

## Control Flow
Drivers use the macros to initialize module-parameter arrays consistently across `SNDRV_CARDS`. Legacy drivers can define the probe helper symbols before including this header, then call the static helper to scan a table ending in `-1` and return the first available resource.

## Dependencies
The macros depend on `SNDRV_CARDS` from ALSA core configuration. IRQ probing includes Linux interrupt support when enabled. IO and DMA helpers rely on resource request/free APIs being visible in the includer context.

## Integration Points
ISA and other legacy sound drivers use these defaults for card index, enable, port, IRQ, DMA, and buffer-size parameters. The helper functions integrate with legacy resource reservation before full device probe.

## Risks
Legacy probing temporarily reserves resources and may be unreliable on modern systems. Default enable behavior differs for PnP versus non-PnP configurations. Array initializer macros assume `SNDRV_CARDS` is in scope and compiler support for designated ranges.

## Test/Build Signals
Build signals are legacy card drivers compiling with the chosen helper defines and parameter arrays. Runtime signals include module parameters defaulting correctly, automatic resource discovery finding expected values, and no leaked IO/IRQ/DMA reservations after failed probes.

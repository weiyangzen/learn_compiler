# Research: sources/linux/include/sound/spear_dma.h

## Purpose
Declares SPEAr platform DMA data used to pass DMAEngine filters and channel data to audio drivers.

## Important APIs/Data Structures
- Structures: `spear_dma_data`.
- Enums: `dma_slave_buswidth`.
- Key macros/constants include `SPEAR_DMA_H`.

## Control Flow
The header has declarative flow only: board data, device-tree/ACPI glue, or driver defaults populate the platform-data struct before probe, and the matching codec/platform driver reads those fields while programming registers and audio routes.

## Dependencies
Direct includes: `<linux/dmaengine.h>`.

## Integration Points
The integration point is the boundary between board/firmware description and the codec/platform driver probe path. Consumers use the struct fields to select register defaults and routing policy.

## Risks
Platform-data values directly influence codec register programming; wrong defaults can mute paths, invert GPIO polarity, or misconfigure microphone/speaker routing.

## Test/Build Signals
Build coverage is the matching codec or platform driver plus any board files using the platform-data struct. Runtime signals include successful probe, sane register programming, working jack/GPIO/mic/speaker routing, and no missing-field warnings.

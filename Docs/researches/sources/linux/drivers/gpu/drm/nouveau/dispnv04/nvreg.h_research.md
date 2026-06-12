# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/nvreg.h

## Purpose
This header defines legacy NVIDIA MMIO register offsets, block sizes, and bit fields used by NV04 through NV4x display, VGA, RAMDAC, TV, overlay, cursor, PGRAPH, and video paths. It is a hardware register map used by the surrounding dispnv04 code.

## Important APIs/Data Structures
- Register block offsets include PMC, PBUS, PFIFO, PTV, PCRTC, PRMCIO, PRAMDAC, PRMDIO, PGRAPH, and PVIDEO ranges.
- Display-oriented definitions cover CRTC, cursor, PLL, DAC, TV timing, flat-panel timing, scaling/debug, TMDS, palette, and TV encoder registers.
- Overlay definitions include both NV10-style PVIDEO buffer registers and NV04 overlay registers such as window, step size, color key, CSC, and FIFO controls.

## Control Flow
The header has no executable flow. Callers use these constants with register helpers such as RAMDAC, VGA CRTC, PTV, and `nvif_wr32`/`nvif_rd32` accessors. Macro offsets with buffer parameters generate per-buffer PVIDEO register addresses.

## Dependencies
It is self-contained except for consumers that know how to perform MMIO access. In this work item, `overlay.c`, `tvnv04.c`, `tvnv17.c`, and `tvmodesnv17.c` consume many of its PVIDEO, PTV, RAMDAC, CRTC, and FP definitions.

## Integration Points
This file is the shared vocabulary for legacy display hardware programming. It lets TV setup, overlay planes, load detection, flat-panel scaling, and cursor code coordinate around the same register names and bit masks.

## Risks
Many names are historical or empirical, and the file contains comments indicating guessed meanings and duplicated definitions such as `NV_PRAMDAC_TV_SETUP`. Because it encodes raw hardware, a wrong bit definition can produce display corruption, failed load detection, or hangs. Consumers must also apply the correct head or buffer offsets.

## Test/Build Signals
Compile success validates syntax and macro availability. Runtime signals are indirect: overlays program expected buffers, TV modes produce stable timings, load detection samples correct pins, and no register access faults or display regressions appear on supported NV04/NV10/NV17/NV4x hardware.

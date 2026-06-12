# Research: sources/linux/drivers/gpu/drm/renesas/rz-du/rzg2l_mipi_dsi.c

## Purpose
This file implements the RZ/G2L and RZ/V2H MIPI DSI encoder as a DRM bridge and MIPI DSI host. It configures D-PHY timing, clocks, resets, video packet timing, HS clock transitions, and command/response transfer through a descriptor engine.

## Important APIs and Data Structures
Key structures are `struct rzg2l_mipi_dsi`, `struct rzg2l_mipi_dsi_hw_info`, `struct rzg2l_mipi_dsi_timings`, `struct rzv2h_dsi_mode_calc`, and RZ/V2H PLL parameter tables. Hardware info callbacks abstract DPHY init/exit, clock configuration, mode-clock validation, and late startup. The MIPI host ops implement attach, detach, and transfer.

## Control Flow
Probe allocates a DRM bridge, parses data lanes, maps MMIO, gets video and LP clocks, obtains resets, enables runtime PM, temporarily initializes the DPHY to read lane capability, registers the MIPI host, and allocates a coherent DCS buffer. Host attach validates lanes and pixel format, records mode flags, finds the downstream bridge, adds the DRM bridge, and configures the CPG DSI divider. Bridge pre-enable starts runtime PM, configures clocks and DPHY, enables lanes, sets global timing, and programs video timing. Bridge enable starts HS clock and video. Disable stops video and HS clock; post-disable exits DPHY and runtime PM. Transfers build one sequence descriptor, optionally copy long payloads to coherent memory, poll descriptor completion, and parse response slot 0 for reads.

## Dependencies
It depends on DRM bridge/MIPI DSI APIs, runtime PM, clocks, resets, MMIO, polling, coherent DMA, local register definitions, and Renesas CPG helpers for RZ/V2H PLL/divider handling.

## Integration Points
RZ/G2L DU encoder attaches to this bridge through DT. Panels use MIPI DSI host transfers for DCS/generic commands. The RZ/V2H path integrates with CPG PLL helpers and imports the `RZV2H_CPG` namespace.

## Risks
There are two distinct hardware paths with different register offsets and PLL logic. RZ/V2H mode validation caches PLL parameters in driver state before enable, so stale or missing validation can force recalculation or failure. Long command payloads are limited to the 128-byte coherent DCS buffer. Probe initializes DPHY with an 80 Mbps placeholder just to read lane capability, making reset and runtime PM ordering sensitive.

## Test and Build Signals
Signals include host registration, panel attach, mode validation against min/max dot clocks, successful DPHY timing and PLL programming, HS clock transition poll success, video ready/stop status, descriptor transfer completion, and read-response parsing for short and long DCS reads.

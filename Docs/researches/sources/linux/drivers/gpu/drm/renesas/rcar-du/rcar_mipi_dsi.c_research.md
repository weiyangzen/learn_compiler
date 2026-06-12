# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_mipi_dsi.c

## Purpose
This file implements the R-Car MIPI DSI encoder as both a DRM bridge and a MIPI DSI host. It configures the DSI PHY/PLL, starts and stops video transmission, attaches panel bridges, and performs register-based MIPI command transfers.

## Important APIs and Data Structures
Exported DU-facing functions are `rcar_mipi_dsi_pclk_enable()` and `rcar_mipi_dsi_pclk_disable()`. Core structures include `struct rcar_mipi_dsi`, `struct rcar_mipi_dsi_device_info`, `struct dsi_setup_info`, and `struct dsi_clk_config`. Hardware models distinguish V3U from V4H using different PLL limits, VCLK divider encoding, and PHTW initialization sequences.

## Control Flow
Probe parses data lanes, maps MMIO, gets clocks and reset, and registers a MIPI DSI host. Host attach validates lane count, records format/mode flags, finds the downstream bridge, and registers the DRM bridge. Pixel-clock enable obtains the atomic mode, enables clocks and reset, calculates PLL parameters, initializes PHY test registers, programs timing and lane registers, waits for PPI/PHY lock, configures display timing, and starts HS clock. Bridge atomic enable starts video; disable stops video. Host transfer creates a DSI packet, programs command registers, polls completion, optionally reads response registers, and limits register-mode payloads to 16 bytes.

## Dependencies
It depends on DRM bridge and MIPI DSI host APIs, clock/reset/MMIO/polling helpers, local DSI register definitions, and device-tree graph bindings.

## Integration Points
R-Car DU output code uses the exported pixel-clock enable/disable hooks around bridge enable. Panels interact through the `mipi_dsi_host_ops` transfer path. The downstream bridge chain is found from DT port 1.

## Risks
PLL parameter search can silently leave invalid zeroed setup if no clock set is found; callers rely on mode limits and supported inputs. Command transfers larger than 16 bytes are unsupported. PHY initialization tables are model-specific and timing-sensitive, with multiple poll timeouts for PHTW, PPI, HS clock, and video state.

## Test and Build Signals
Build with `CONFIG_DRM_RCAR_MIPI_DSI`. Runtime signals are host registration, panel attach, valid rejection of pixel clocks over 297 MHz, successful DCS command traffic, PHY lock, HS clock start, and video-ready status on V3U and V4H compatible devices.

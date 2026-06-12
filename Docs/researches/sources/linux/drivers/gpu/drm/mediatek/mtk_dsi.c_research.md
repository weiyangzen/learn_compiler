# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_dsi.c

## Purpose
Implements the MediaTek MIPI DSI host and DRM bridge. It owns DSI register programming, D-PHY timing, command transfer, IRQ completion waiting, encoder attachment, bridge power sequencing, and platform binding for several SoC register layouts.

## Important APIs/Data Structures
`struct mtk_dsi` is the main runtime object, combining `mipi_dsi_host`, `drm_encoder`, `drm_bridge`, clocks, PHY, current video mode, DSI format/lanes, IRQ wait queue, and SoC-specific `mtk_dsi_driver_data`. `struct mtk_phy_timing` stores computed LP/HS timing fields. Public entry points include `mtk_dsi_ddp_start()` and `mtk_dsi_ddp_stop()` for the display pipeline.

## Control Flow
`mtk_dsi_probe()` allocates the bridge-backed object, maps registers, gets clocks/PHY/IRQ, registers the MIPI host, and requests the IRQ. Panel attach records lanes/format/mode flags, finds the downstream bridge, adds the DRM bridge, and registers the component. Atomic pre-enable powers clocks/PHY, configures timing, and prepares lanes; enable starts output; disable/post-disable stop output and power off. Host transfers switch video mode to command mode when needed, queue short or long packets, wait for IRQ flags, and copy readback data.

## Dependencies
Uses DRM bridge/encoder helpers, MIPI DSI host APIs, platform resources, clk, PHY, reset, wait queues, and MediaTek DRM helpers such as `mtk_find_possible_crtcs()`.

## Integration Points
Participates as both a MIPI DSI host for panels/bridges and a DRM bridge for the MediaTek encoder pipeline. Component bind initializes the encoder and bridge attachment. Display pipeline code can call DDP start/stop.

## Risks
Power sequencing is sensitive because command transfers can temporarily leave video mode. IRQ wait timeouts, bad long-packet sizing, and SoC-specific register offsets can break panel init. The code has multiple data-path variants controlled by `driver_data`, so new SoCs need careful feature flags.

## Test/Build Signals
Build coverage requires the MediaTek DRM DSI driver and MIPI DSI/DRM bridge APIs. Runtime signals are successful host registration, bridge attach, panel command transactions without `-ETIME`, and visible modes passing `mtk_dsi_bridge_mode_valid()`.

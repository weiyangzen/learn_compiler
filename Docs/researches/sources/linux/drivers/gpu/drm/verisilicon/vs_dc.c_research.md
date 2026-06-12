# Research: sources/linux/drivers/gpu/drm/verisilicon/vs_dc.c

## Purpose
Implements the platform driver for the Verisilicon display controller: device-tree discovery, reset/clock/register setup, IRQ registration, chip identity detection, and DRM initialization/finalization.

## Important APIs/Data Structures
`vs_dc_regmap_cfg` defines 32-bit MMIO regmap access. `vs_dc_probe()` populates `struct vs_dc`. `vs_dc_irq_handler()` reads top IRQ status and delegates to DRM. The platform driver matches `verisilicon,dc`.

## Control Flow
Probe validates OF node and downstream ports, sets a 32-bit DMA mask, allocates state, gets reset lines and core/axi/ahb clocks, deasserts resets, maps registers, initializes regmap, reads chip identity, gets per-output pixel clocks, requests IRQ, stores drvdata, and calls `vs_drm_initialize()`. Remove finalizes DRM and asserts resets. Shutdown delegates to DRM shutdown.

## Dependencies
Uses platform driver APIs, OF graph, DMA mask setup, resets, clocks, MMIO regmap, IRQ helpers, and internal `vs_drm`/`vs_hwdb` interfaces.

## Integration Points
This file is the hardware-facing entry point. It owns `struct vs_dc`, which all DRM objects use for regmap, clocks, identity, and reset state.

## Risks
Probe error paths must reassert reset after deassertion. Port count must not exceed hardware display count. IRQ status is named ACK but only read here; hardware semantics must match.

## Test/Build Signals
Build requires platform, OF, regmap, reset, clock, and DRM symbols. Runtime signals include chip identity log, successful pixel clock acquisition, IRQ delivery, DRM device registration, and clean reset assertion on remove.

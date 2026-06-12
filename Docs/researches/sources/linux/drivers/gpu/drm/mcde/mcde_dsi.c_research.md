# Research: sources/linux/drivers/gpu/drm/mcde/mcde_dsi.c

## Purpose
This file implements the MCDE DSI host, DRM bridge, component subdriver, DSI interrupt handling, direct command transfer path, DSI PHY/link startup, video-mode timing programming, and bridge integration with downstream panels.

## Important APIs and Data Structures
`struct mcde_dsi` stores device state, MCDE back-pointer, bridge, panel, MIPI DSI host/device, selected mode, HS/LP clocks/frequencies, MMIO base, and PRCMU regmap. Public APIs used by the display pipe are `mcde_dsi_irq()`, `mcde_dsi_te_request()`, `mcde_dsi_enable()`, `mcde_dsi_disable()`, and `mcde_dsi_driver`. Host operations implement attach, detach, and transfer; bridge operations implement attach and mode-set.

## Control Flow
Probe maps DSI registers, locates PRCMU syscon reset control, registers a MIPI DSI host, and joins the component framework. Bind obtains HS/LP clocks, discovers a child panel or bridge, creates a panel bridge when needed, adds the MCDE DSI bridge, and assigns it as the MCDE output bridge. DSI host attach validates one or two lanes and sets MCDE flow mode based on video-vs-command flags. Display enable calls `mcde_dsi_enable()`, which sets clock rates, toggles PRCMU reset, starts the DSI link/PHY, programs video mode when needed, and enables video or command mode. Direct transfers write command registers, poll completion with retries, and support up to 16 TX bytes or 4 RX bytes.

## Dependencies
The file depends on Linux component, platform, syscon/regmap, clocks, OF, regulators indirectly through MCDE, and DRM bridge/panel/MIPI DSI helpers. Register constants come from `mcde_dsi_regs.h`, and shared MCDE state comes from `mcde_drm.h`.

## Integration Points
`mcde_drv.c` registers this as a component driver and matches it before DRM bind. `mcde_display.c` drives the bridge directly during display enable/disable and uses DSI IRQ/TE helpers during update flow. Downstream panel drivers attach through the MIPI DSI host and DRM bridge chain.

## Risks
Transfer support is limited to short bounded buffers, with a FIXME for reads over four bytes. Several video timing calculations are vendor-derived and marked uncertain, especially byte-vs-pixel units and burst packet sizing. Reset code currently targets DSI0 reset bits only. Non-panel bridges are detected but rejected as unsupported.

## Test and Build Signals
Runtime signals include DSI host registration, panel attachment logs, bridge attach success, HS/LP clock rate logs, DSI link enabled logs, direct command completion, video-mode status without missing data/VSYNC errors, and TE IRQ behavior for command panels.

# Research: sources/linux/drivers/gpu/drm/bridge/cadence/cdns-dsi-core.c

## Purpose

This file implements the Cadence MIPI DSI host and DRM bridge core. It exposes a `mipi_dsi_host` for downstream DSI devices, creates the upstream DRM bridge only after a DSI peripheral attaches, programs DSI video timings and DPHY state, and handles direct command transfers through the Cadence command FIFO.

## Important APIs/Data Structures

- `struct cdns_dsi` is the central device object from `cdns-dsi-core.h`; this file fills its MMIO resources, clocks, reset, PHY, FIFO depths, host ops, input bridge, output device, and platform hooks.
- `struct cdns_dsi_bridge_state` extends `drm_bridge_state` with a cached `struct cdns_dsi_cfg` generated during atomic check.
- `cdns_dsi_ops` implements `.attach`, `.detach`, and `.transfer` for MIPI DSI clients.
- `cdns_dsi_bridge_funcs` implements atomic bridge attach, mode validation, pre-enable/post-disable, bus format negotiation, and state allocation.
- Register programming is built from many local register/bit macros for main control, DPHY configuration, DPI timing, command mode, status, and interrupt masks.

## Control Flow

- `cdns_dsi_drm_probe()` allocates the bridge-backed device, maps MMIO, gets `dsi_p_clk`, `dsi_sys_clk`, optional reset, IRQ, and DPHY, validates the Cadence vendor ID, reads FIFO depths, masks interrupts, runs optional platform `init`, and registers the MIPI DSI host.
- `cdns_dsi_attach()` resolves the output bridge from the OF graph using the DSI channel, stores the DSI device and next bridge, then registers the input DRM bridge so the display pipeline can bind.
- Atomic check converts the adjusted display mode into DSI horizontal packet timings, computes default MIPI DPHY parameters from pixel clock, bpp, and lane count, validates the PHY, and stores the DSI configuration in bridge state.
- `cdns_dsi_bridge_atomic_pre_enable()` runs before the DPI source starts. It resumes runtime PM, calls platform `enable`, initializes the link and PHY, waits for lanes, programs video mode registers and packet timings, and enables video flow.
- `cdns_dsi_bridge_atomic_post_disable()` disables video after the DPI source has stopped, calls platform `disable`, powers off/exits the DPHY, clears initialized flags, and drops runtime PM.
- `cdns_dsi_transfer()` resumes the device, initializes the link, builds a DSI packet, bounds-checks TX/RX sizes against FIFOs, writes command payload words, waits for an IRQ-driven completion, handles timeout/error status bits, and copies read data back.

## Dependencies

- DRM bridge, atomic state, OF bridge lookup, and media bus format helpers.
- MIPI DSI host/device helpers, packet creation, and pixel-format-to-bpp conversion.
- Linux MMIO, IRQ, completion, clock, reset, runtime PM, and `readl_poll_timeout` facilities.
- Generic PHY MIPI DPHY APIs for default configuration, validation, init/configure/power operations.
- Optional platform operations from `cdns-dsi-j721e.c` when `CONFIG_DRM_CDNS_DSI_J721E` is enabled.

## Integration Points

- Device tree compatibles are `cdns,dsi` and optionally `ti,j721e-dsi`.
- The upstream DRM pipeline sees `input.bridge`; the downstream panel or bridge is found through the DSI output graph port.
- MIPI DSI peripheral drivers call host `.attach`, `.detach`, and `.transfer`.
- Runtime PM gates the DSI clocks/reset via `cdns_dsi_suspend()` and `cdns_dsi_resume()`.
- Platform-specific wrappers can map extra registers and select SoC-level input routing through `struct cdns_dsi_platform_ops`.

## Risks

- Bridge registration is deferred until DSI attach, so graph ordering and probe deferral are central to whether the bridge chain appears.
- The pre-enable/post-disable placement is intentional to avoid accepting live DPI pixels while the DSI controller is disabled; moving this to normal enable/disable can cause visible corruption.
- Direct command transfer relies on interrupt completion and status masking; missing status bits can produce timeouts or stale completions.
- Timing conversion depends on DSI mode flags, bpp, and lane count; unsupported packet geometry can pass mode validation but fail PHY validation or panel operation.
- Error paths around runtime PM in pre-enable and transfer must balance puts with successful resumes.

## Test/Build Signals

- Build coverage requires `CONFIG_DRM_CDNS_DSI` and, for TI wrapper paths, `CONFIG_DRM_CDNS_DSI_J721E`.
- Probe logs should confirm a valid Cadence vendor ID and no platform initialization failure.
- Display enable should exercise atomic check, DPHY validation, link initialization, and video register programming.
- Panel command traffic should exercise `mipi_dsi_host_ops.transfer`, including read, write, ACK, timeout, and FIFO size paths.
- Suspend/resume testing should verify clock/reset sequencing and that command transfers still work after runtime PM resumes.

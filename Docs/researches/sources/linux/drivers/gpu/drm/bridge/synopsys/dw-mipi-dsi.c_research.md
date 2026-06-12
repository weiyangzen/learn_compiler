# Research: sources/linux/drivers/gpu/drm/bridge/synopsys/dw-mipi-dsi.c

## Purpose

`dw-mipi-dsi.c` is the reusable Synopsys DesignWare MIPI DSI host-controller core for the original DSI IP generation. It exposes a MIPI DSI host for panel/peripheral attachment and a DRM bridge for encoder integration, while delegating SoC-specific PHY and mode policy to platform data.

## Important APIs/data structures

- `struct dw_mipi_dsi` is the private state. It embeds `struct drm_bridge` and `struct mipi_dsi_host`, stores MMIO base, pixel clock, current DSI channel/lane/format/mode flags, current DRM mode, panel bridge, platform data, optional debugfs VPG state, and optional master/slave links for dual-DSI.
- `dw_mipi_dsi_host_ops` provides `.attach`, `.detach`, and `.transfer` for MIPI DSI peripherals.
- `dw_mipi_dsi_bridge_funcs` provides atomic bridge state helpers, input bus-format negotiation, atomic check, pre-enable/enable/post-disable, mode set/valid, and attach.
- Exported APIs include `dw_mipi_dsi_probe()`, `dw_mipi_dsi_remove()`, `dw_mipi_dsi_bind()`, `dw_mipi_dsi_unbind()`, `dw_mipi_dsi_set_slave()`, and `dw_mipi_dsi_get_bridge()`.
- Platform callbacks from `struct dw_mipi_dsi_plat_data` and PHY callbacks from `struct dw_mipi_dsi_phy_ops` are central: `init`, `get_lane_mbps`, `get_timing`, optional `get_esc_clk_rate`, optional power callbacks, host attach/detach, mode validation, mode fixup, and input-bus-format selection.

## Control flow

`__dw_mipi_dsi_probe()` allocates the bridge object, validates mandatory PHY callbacks, maps MMIO unless supplied by platform data, obtains `pclk`, optionally toggles the `apb` reset, initializes debugfs, enables runtime PM, registers the MIPI DSI host, and prepares bridge metadata. The exported `dw_mipi_dsi_probe()` wraps this path.

Peripheral attachment starts in `dw_mipi_dsi_host_attach()`. It validates lane count, records channel/lanes/format/mode flags from the `mipi_dsi_device`, obtains the downstream panel bridge from graph port 1, marks that bridge with `pre_enable_prev_first`, adds the DSI bridge, and calls optional platform host attach. Detach reverses platform host work, removes the OF panel bridge, and removes the DSI bridge.

Transfers use `mipi_dsi_create_packet()`, configure low-power/high-speed command behavior, write payload words and packet headers through the generic packet FIFO, optionally read response data, and mirror writes to a slave controller in dual-DSI mode.

Bridge mode preparation is split across callbacks. `mode_set()` stores the adjusted mode. `atomic_pre_enable()` calls `dw_mipi_dsi_mode_set()` for the master and optional slave; this enables clocks/runtime PM, asks the PHY for lane rate, configures escape clock, DPI, packet handler, video packet size, command mode, line/vertical timings, D-PHY timings/interface, clears errors, initializes/enables the PHY, waits two frames, switches to command mode for panel prepare, and powers the PHY on. `atomic_enable()` switches to video mode. `atomic_post_disable()` switches back to command mode, powers off the PHY, disables controllers/clocks, and drops runtime PM.

## Dependencies

The file depends on Linux clocks, reset controls, runtime PM, MMIO polling, debugfs, math helpers, media bus formats, MIPI display definitions, DRM bridge/atomic/connector/modes helpers, and MIPI DSI host APIs. It uses the public DesignWare DSI platform contract from `<drm/bridge/dw_mipi_dsi.h>`.

## Integration points

SoC glue calls `dw_mipi_dsi_probe()` and later attaches the returned bridge to an encoder through `dw_mipi_dsi_bind()` or by retrieving the bridge with `dw_mipi_dsi_get_bridge()`. Panel drivers attach as MIPI DSI devices to the registered host. The downstream panel bridge is discovered from device tree graph port 1.

Dual-DSI is integrated through `dw_mipi_dsi_set_slave()`, which cross-links master and slave controllers and mirrors already attached display settings into the slave. Platform-specific PHY code supplies lane rate and timing calculations, and optional mode callbacks let glue drivers constrain or adjust modes.

## Risks

- Many timing calculations are approximate or explicitly marked as TODO, especially non-burst video packet sizing, timeout counters, and stop-wait timing.
- Dual-DSI state is manually mirrored; attaching a slave after partial setup requires the copied lane/channel/format/mode fields to be correct.
- Error handling for several PHY operations logs but continues, which may leave partially configured hardware.
- Command FIFO polling and payload packing are sensitive to packet size and FIFO status bits.
- Runtime PM and clock enable/disable balance spans master/slave paths and bridge callback order.

## Test/build signals

The file exports GPL symbols and declares `MODULE_ALIAS("platform:dw-mipi-dsi")`; it is not a self-registering platform driver by itself. Build signals are successful compilation with DRM bridge, MIPI DSI, runtime PM, reset, and optional debugfs. Runtime signals include MIPI host registration, panel attach, bridge attach, successful PHY lane-rate/timing callbacks, absence of FIFO/PHY poll timeouts, and visible mode transitions from command to video mode.

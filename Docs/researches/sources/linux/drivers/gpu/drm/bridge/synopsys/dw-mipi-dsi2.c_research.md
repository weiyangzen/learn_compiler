# Research: sources/linux/drivers/gpu/drm/bridge/synopsys/dw-mipi-dsi2.c

## Purpose

`dw-mipi-dsi2.c` is the reusable bridge and MIPI DSI host core for the newer Synopsys DesignWare MIPI DSI2 controller. It performs regmap-based controller setup, command-interface transfers, D-PHY/IPI timing setup, and DRM bridge lifecycle handling while leaving PHY calculations and platform policy to glue code.

## Important APIs/data structures

- `struct dw_mipi_dsi2` is the private state. It embeds `struct drm_bridge` and `struct mipi_dsi_host`, holds the downstream panel bridge, device, regmap, `pclk`, `sys_clk`, lane rate, DSI channel/lanes/format/mode flags, cached DRM mode, and platform data.
- `enum vid_mode_type`, `enum mode_ctrl`, and `enum ppi_width` describe controller mode values written to DSI2 registers.
- `dw_mipi_dsi2_host_ops` implements host attach/detach/transfer.
- `dw_mipi_dsi2_bridge_funcs` implements DRM bridge atomic helpers, input bus-format negotiation, atomic check, pre-enable/enable/post-disable, mode set/valid, and attach.
- Exported APIs include `dw_mipi_dsi2_probe()`, `dw_mipi_dsi2_remove()`, `dw_mipi_dsi2_bind()`, and `dw_mipi_dsi2_unbind()`.
- Platform data and PHY ops from `<drm/bridge/dw_mipi_dsi2.h>` provide mandatory `init`, `get_lane_mbps`, and `get_timing`, plus optional interface, power, mode, host, and bus-format hooks.

## Control flow

`__dw_mipi_dsi2_probe()` allocates the bridge, validates mandatory PHY callbacks, creates a regmap from MMIO unless one is supplied, obtains `pclk` and `sys` clocks, optionally toggles the `apb` reset, enables runtime PM with device-managed cleanup, registers the MIPI DSI host, and stores bridge metadata.

`dw_mipi_dsi2_host_attach()` validates the requested lane count, records DSI device parameters, obtains the downstream bridge from graph port 1, sets `pre_enable_prev_first`, adds the bridge, and invokes optional platform host attach. Detach calls optional platform detach, removes the bridge, and removes the OF panel bridge.

Command transfer goes through the CRI command interface. `dw_mipi_dsi2_host_transfer()` sets LPDT command behavior, creates a MIPI DSI packet, waits for CRI FIFOs to become idle, writes payload and header, and optionally reads back response header/payload when `rx_buf` is present.

Bridge enable sequencing starts with `mode_set()` caching the adjusted mode. `atomic_pre_enable()` calls `dw_mipi_dsi2_mode_set()`, which enables clocks, obtains lane Mbps, gets runtime PM, soft-resets the host, powers the block down, selects manual mode, initializes PHY mode/clock ratios/timings, powers on the PHY, configures packet options, updates continuous/non-continuous clock mode, powers the controller up, enters command mode, and programs IPI color/timing registers. `atomic_enable()` then enters video mode for video panels or data-stream mode otherwise. `atomic_post_disable()` clears pixel packet size, returns to command mode, resets power, powers off the PHY, disables clocks, and drops runtime PM.

## Dependencies

The file depends on Linux bitfield helpers, clocks, reset controls, regmap, MMIO polling, runtime PM, media bus formats, MIPI display definitions, DRM bridge/atomic/MIPI DSI/OF helpers, and the public DSI2 platform contract. Unlike the older DSI core, register access is centralized through `struct regmap`.

## Integration points

SoC glue constructs the core via `dw_mipi_dsi2_probe()` and attaches it to a DRM encoder through `dw_mipi_dsi2_bind()`. Panel/peripheral drivers attach to the registered `mipi_dsi_host`; the downstream bridge comes from device tree graph port 1. Platform PHY code supplies lane rate, timing, optional interface width, and power sequencing.

The bridge participates in DRM bus-format negotiation using either platform `get_input_bus_fmts()` or a single `MEDIA_BUS_FMT_FIXED` fallback. Platform `mode_fixup()` and `mode_valid()` callbacks can adjust or reject modes before register programming.

## Risks

- The driver requires both `pclk` and `sys_clk`; clock rate errors affect escape clock dividers and PHY/IPI ratio calculations.
- DSI2 mode transitions are polled through `DSI2_MODE_STATUS`; timeout paths log errors but may leave hardware in the previous mode.
- Command-interface read/write paths depend on CRI FIFO-idle and read-data-available bits; stale FIFO state can block transfers.
- PHY interface handling assumes valid platform-provided parameters. Unsupported PPI widths are only avoided because probe-time/platform validation is expected.
- Runtime PM and clock enable/disable balance is concentrated in bridge callbacks, so abnormal bridge ordering can leave clocks or the controller active.

## Test/build signals

The file exports GPL symbols and declares `MODULE_ALIAS("platform:dw-mipi-dsi2")`. Build signals include successful compilation with regmap, DRM bridge, MIPI DSI, runtime PM, reset, and clock support. Runtime signals include host registration, panel attach, no CRI FIFO timeout during transfers, no mode-status timeout during command/video/data-stream transitions, and correct visible output after `atomic_enable()`.

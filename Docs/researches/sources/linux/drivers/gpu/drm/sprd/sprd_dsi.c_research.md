# Research: sources/linux/drivers/gpu/drm/sprd/sprd_dsi.c

## Purpose
Implements the Unisoc MIPI DSI host, DRM encoder integration, D-PHY test-interface regmap, packet transfer, video/cmd mode setup, and component binding.

## Important APIs/data structures
Defines register helpers, `sprd_dsi_host_ops`, encoder helper funcs, component ops, `sprd_dsi_driver`, and many DSI/PHY register fields. Uses `struct sprd_dsi` and `struct dsi_context`.

## Control flow
Probe registers a MIPI DSI host. Host attach records the slave, derives command/video work mode and burst mode, and adds the component. Bind initializes the DRM encoder, attaches the downstream bridge, and maps DSI/PHY resources. Encoder enable initializes host registers, configures DPI or eDPI packet timing, programs D-PHY PLL/timing, selects work mode, resets state, configures clock lane behavior, and starts the DPU. Transfer sends generic/DCS writes or reads through command FIFOs.

## Dependencies
Depends on MIPI DSI core, DRM bridge/OF helpers, component framework, platform MMIO, regmap, and PLL helpers from `megacores_pll.c`.

## Integration points
The DPU decides interface type from the attached DSI slave mode flags, while this file calls `sprd_dpu_run()`/`sprd_dpu_stop()`. The panel bridge is fetched from DT graph port 1.

## Risks
FIFO wait loops and PLL lock polling can time out. Several helpers log but continue on unsupported formats. `sprd_dsi_context_init()` initializes `enabled = true`, so the first encoder enable warns and returns unless previous state handling changes this path.

## Test/build signals
Builds into `sprd-drm.o`. Runtime signals include host attach, bridge attach, successful PLL lock, packet transfer success, and DPU start/stop without timeout.

# Research: sources/linux/drivers/gpu/drm/adp/adp-mipi.c

## Purpose

`adp-mipi.c` implements the MIPI DSI companion for the Apple Display Pipe DRM driver. It registers a platform driver that exposes a MIPI DSI host and DRM bridge, transfers DSI packets through ADP MIPI MMIO FIFOs, and attaches the next bridge in the device-tree graph.

## Important APIs/Data Structures

The main private object is `struct adp_mipi_drv_private`, containing a `struct mipi_dsi_host`, a `struct drm_bridge`, a pointer to the next bridge, and the mapped MIPI MMIO base.

Important operations include `adp_dsi_host_transfer()`, `adp_dsi_host_attach()`, `adp_dsi_host_detach()`, and `adp_dsi_bridge_attach()`. Low-level helpers write command headers and payload data through `DSI_GEN_HDR`, `DSI_GEN_PLD_DATA`, and `DSI_CMD_PKT_STATUS`, polling FIFO state bits such as `GEN_CMD_FULL`, `GEN_CMD_EMPTY`, `GEN_PLD_W_FULL`, `GEN_PLD_W_EMPTY`, `GEN_PLD_R_EMPTY`, and `GEN_RD_CMD_BUSY`.

## Control Flow

Probe allocates a bridge/private structure with `devm_drm_bridge_alloc()`, maps MMIO resource 0, initializes the DSI host callbacks, initializes the bridge node/type, stores driver data, and registers the MIPI DSI host.

When a DSI device attaches, the driver finds the downstream bridge from graph endpoint 1, stores it, adds its bridge, and registers a component. Detach removes the component and bridge. Bridge attach forwards the encoder attachment to the downstream bridge.

DSI transfer creates a packet from the message, writes payload words into the payload FIFO, writes the packet header after command FIFO availability, then optionally reads response bytes from the payload FIFO after the read command is no longer busy.

## Dependencies

The file depends on platform devices, OF graph data, component framework, MMIO polling via `readl_poll_timeout`, DRM bridge APIs, and DRM MIPI DSI APIs. It relies on the ADP Kconfig selecting `DRM_MIPI_DSI` and bridge helpers.

## Integration Points

Runtime integration is through device-tree compatible `apple,h7-display-pipe-mipi`. The driver provides a DSI host for panel/bridge devices and a DRM bridge for the ADP display-pipe driver. Component registration lets the ADP master bind once graph components are available.

## Risks

FIFO polling timeouts are the main runtime failure mode; incorrect status bit interpretation can hang or drop panel commands. The transfer path writes payload before the header and assumes packet creation/header layout matches the controller. Attach uses endpoint indexes directly, so device-tree graph shape must match the driver's expectation. The bind/unbind component callbacks are empty, so lifecycle correctness relies on host/bridge registration and the master driver rather than local setup.

## Test/Build Signals

Build signals include successful compilation of `adpdrm-mipi.o` under `CONFIG_DRM_ADP`. Runtime signals include successful platform probe for `apple,h7-display-pipe-mipi`, DSI host registration, downstream bridge discovery, component add/remove, and panel command transfers without FIFO timeout errors.

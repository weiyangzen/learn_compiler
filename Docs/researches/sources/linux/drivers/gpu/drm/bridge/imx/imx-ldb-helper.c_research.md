# Research: sources/linux/drivers/gpu/drm/bridge/imx/imx-ldb-helper.c

## Purpose

This file implements shared helper routines for i.MX LVDS Display Bridge drivers. It handles channel discovery, bridge attachment, bus-format state capture, common LDB control-bit composition, and bridge registration/removal for one or two LDB channels.

## Important APIs/Data Structures

- `ldb_channel_is_single_link()` and `ldb_channel_is_split_link()` classify channel link modes.
- `ldb_bridge_atomic_check_helper()` records negotiated input/output bus formats in the channel.
- `ldb_bridge_mode_set_helper()` updates common `ldb_ctrl` bits for split mode, data width, and JEIDA/SPWG mapping.
- `ldb_bridge_enable_helper()` and `ldb_bridge_disable_helper()` write or clear common channel enable bits in the syscon control register.
- `ldb_init_helper()` discovers available channel child nodes and resolves the parent syscon regmap.
- `ldb_find_next_bridge_helper()`, `ldb_add_bridge_helper()`, and `ldb_remove_bridge_helper()` manage downstream bridge discovery and DRM bridge registration.
- All helper entry points are exported with `EXPORT_SYMBOL_GPL`.

## Control Flow

- A platform LDB driver allocates per-channel `struct ldb_channel` objects, fills `ldb->dev`, `ldb->ctrl_reg`, and channel pointers, then calls `ldb_init_helper()`.
- `ldb_init_helper()` gets the parent regmap and iterates available child nodes, reading `reg` as channel index and marking channels available.
- The platform driver determines link type, gets PHY/clock resources, calls `ldb_find_next_bridge_helper()`, then `ldb_add_bridge_helper()`.
- During DRM attach, `ldb_bridge_attach_helper()` requires no-connector attach and chains to the channel's next bridge.
- During atomic operation, platform code calls the atomic check/mode-set/enable/disable helpers around SoC-specific programming.
- Remove calls `ldb_remove_bridge_helper()` to unregister available channel bridges.

## Dependencies

- `imx-ldb-helper.h` for shared structures and control-bit macros.
- DRM bridge, OF graph bridge lookup, media bus formats, syscon regmap, and module export infrastructure.
- Platform LDB drivers supply channel allocations and bridge function tables.

## Integration Points

- Used directly by `imx8qm-ldb.c` and other i.MX LDB implementations in this directory.
- Downstream bridges are looked up from each channel node's port 1 endpoint.
- The helper centralizes the common `LDB_*` bit layout shared across i.MX LVDS blocks.

## Risks

- `ldb_init_helper()` stores child node pointers without immediately dropping references, so platform lifetime expectations must match the helper pattern.
- Invalid or duplicate channel `reg` properties can leave partial channel state.
- `ldb_ctrl` is an accumulated shadow register; platform mode-set code must clear or initialize it appropriately before reuse.
- The attach helper rejects connector creation, requiring upstream bridge chains to use no-connector mode.

## Test/Build Signals

- Build coverage requires `CONFIG_DRM_IMX_LDB_HELPER`.
- Probe tests should cover zero channels, invalid `reg`, one-channel, and two-channel device tree layouts.
- Atomic tests should confirm bus format capture and LDB control bits for SPWG18, SPWG24, JEIDA24, and split-link modes.

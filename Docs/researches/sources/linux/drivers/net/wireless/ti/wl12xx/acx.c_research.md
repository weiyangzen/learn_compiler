# Research: sources/linux/drivers/net/wireless/ti/wl12xx/acx.c

## Purpose
`acx.c` provides a wl12xx-specific ACX configuration helper for setting the host interface configuration bitmap in firmware.

## Important APIs/Data Structures
The exported API is `wl1271_acx_host_if_cfg_bitmap(struct wl1271 *wl, u32 host_cfg_bitmap)`. It allocates `struct wl1271_acx_host_config_bitmap`, fills `host_cfg_bitmap` in little-endian form, and sends `ACX_HOST_IF_CFG_BITMAP`.

## Control Flow
The function allocates the command structure, stores the bitmap, calls `wl1271_cmd_configure()`, logs warning on failure, frees the structure, and returns the command result or allocation error.

## Dependencies
It depends on wlcore command/debug/ACX helpers and local `acx.h` for the command payload structure. The bitmap values are chosen by `main.c`, especially for wl128x host FIFO and SDIO padding behavior.

## Integration Points
`wl12xx_hw_init()` calls this helper for wl128x before memory configuration, because host interface padding/FIFO settings affect subsequent data-path setup.

## Risks
The helper assumes firmware accepts the bitmap before memory config. Incorrect bitmap selection can break SDIO alignment or RX FIFO behavior. Allocation failure prevents hardware initialization.

## Test/Build Signals
Build validates wlcore command linkage. Runtime signals are successful wl128x initialization, no "bitmap config opt failed" warning, and functioning TX/RX with expected block alignment.

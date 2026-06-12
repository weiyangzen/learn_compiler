# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_hwmon.c

## Purpose
This file registers Linux hwmon support for NFP temperature and power sensors exposed by NSP.

## Important APIs and Data Structures
- `nfp_hwmon_register()` and `nfp_hwmon_unregister()` are the PF lifecycle entry points.
- `nfp_hwmon_read()` serves hwmon reads for input and static limit attributes.
- `nfp_hwmon_is_visible()` exposes supported temp/power files as read-only.
- Constants define chip temperature max/critical and power max values.
- `nfp_hwmon_info`, `nfp_hwmon_ops`, and `nfp_chip_info` describe the hwmon device.

## Control Flow
Registration is skipped when hwmon is not reachable, NSP info is absent, or the NSP sensor mask is empty. Reads return fixed limits for max/crit attributes, map channel/type to NSP sensor IDs for input values, check the sensor mask, and call `nfp_hwmon_read_sensor()`.

## Dependencies
It depends on Linux hwmon, bitops, NFP CPP/NSP APIs, and `struct nfp_pf` from `nfp_main.h`.

## Integration Points
`nfp_main.c` calls registration after `nfp_net_pci_probe()` succeeds and unregisters during shutdown. The `struct nfp_pf` pointer is stored as device driver data for hwmon reads.

## Risks
Sensor IDs are derived from channel numbers; adding/removing channels must preserve the mapping to NSP IDs. Registration silently skips missing sensors, so absence of hwmon files may be expected. Fixed max/critical values may not reflect board-specific limits.

## Test and Build Signals
Build coverage depends on `CONFIG_HWMON` reachability. Runtime signals are hwmon device creation, readable temp/power input files on boards with sensor masks, and clean unregister on driver removal.

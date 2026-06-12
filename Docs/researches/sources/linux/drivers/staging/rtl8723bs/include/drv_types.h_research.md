# Research: sources/linux/drivers/staging/rtl8723bs/include/drv_types.h

## Purpose
This header defines the central driver object model used by the RTL8723BS HAL. It aggregates registry settings, device-object state, adapter state, traffic statistics, CAM cache data, interface hooks, and common helper macros for adapter, power, IO, TX, and RX access.

## Important APIs and Data Structures
Major structures are `struct registry_priv`, `struct rtw_traffic_statistics`, `struct cam_ctl_t`, `struct cam_entry_cache`, `struct dvobj_priv`, and `struct adapter`. `registry_priv` stores module/registry settings for wireless mode, channel, power management, aggregation, HT features, antenna, channel plan, and Tx power controls. `dvobj_priv` owns shared hardware locks, adapter pointers, CAM cache, pipe mapping, SDIO `intf_data`, power control, and traffic stats. `adapter` embeds MLME, command, IO, xmit, recv, station, security, registry, EEPROM, netdev, wireless-dev, firmware, and thread state. Helper macros include `GET_PRIMARY_ADAPTER()`, `GET_IFACE_NUMS()`, `GET_ADAPTER()`, `adapter_to_dvobj()`, `adapter_to_pwrctl()`, `RTW_CANNOT_IO()`, `RTW_CANNOT_RX()`, `RTW_CANNOT_TX()`, and `myid()`.

## Control Flow
The header is declarative, but its inline helpers and macros shape runtime flow. Disable-function bits gate IO/RX/TX decisions. `dvobj_to_dev()` returns the SDIO function device for firmware loading. `RTW_ENABLE_FUNC()` clears disable bits atomically. `myid()` exposes the adapter MAC address from EEPROM state.

## Dependencies
This header includes Linux signal and network headers plus the driver stack for basic types, OS services, byte order, WLAN definitions, RF/HT/cmd/security/xmit/recv/efuse/HAL/MLME/IO/event/AP/cfg80211 support, and `drv_types_sdio.h`. It also includes SDIO ops and HAL headers at the end.

## Integration Points
Every listed C file operates through `struct adapter` and often through `GET_HAL_DATA()` from `hal_data.h`. `rtl8723b_hal_init.c` uses netdev, MLME, xmit, recv, EEPROM, registry, and power fields. `sdio_halinit.c` uses `dvobj_priv`, `pwrctrl_priv`, and registry state. `sdio_ops.c` uses `iopriv`, `intf_data`, power state, and event work. TX/RX files use embedded `xmitpriv` and `recvpriv`.

## Risks
This is a broad include hub, so changes can cause large rebuilds and circular include issues. `dvobj_to_dev()` assumes SDIO by returning `dvobj->intf_data.func->dev`. Many fields are public and mutable across subsystems, increasing race risk. The disable-function macros are atomic at the bitset level but not full synchronization for object lifetime.

## Test and Build Signals
Build signals include successful compilation of all listed HAL sources with a complete `struct adapter`. Runtime signals include valid `dvobj`, SDIO function pointer for firmware loading, correct primary adapter access, stable IO/RX/TX disable behavior during stop/remove, and consistent registry settings driving initialization.

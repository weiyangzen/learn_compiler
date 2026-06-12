# Research: sources/linux/drivers/net/ethernet/atheros/alx/ethtool.c

## Purpose
This file implements ethtool operations for the ALX PCIe Ethernet driver, including link settings, pause parameters, message level control, and hardware statistics export.

## Important APIs/Data Structures
- `alx_ethtool_ops` is the exported ethtool operation table installed by `main.c`.
- `alx_gstrings_stats` names each field in `struct alx_hw_stats`.
- `alx_get_link_ksettings()` and `alx_set_link_ksettings()` translate between ethtool link modes and the driver's legacy advertisement fields.
- `alx_get_pauseparam()` and `alx_set_pauseparam()` expose flow-control configuration.
- `alx_get_ethtool_stats()` updates and copies `hw->stats`.

## Control Flow
Getters read `struct alx_hw` state under `alx->mtx` or `stats_lock`. Link-setting changes validate autoneg or forced modes, reject unsupported forced 1000 Mbps, update `hw->adv_cfg`, and call `alx_setup_speed_duplex()`. Pause changes compute `ALX_FC_*` bits, optionally restart PHY autoneg, update MAC flow-control registers, and store the new mode. Stats retrieval calls `alx_update_hw_stats()` because hardware counters clear on read and the driver accumulates them.

## Dependencies
This file depends on Linux ethtool, MDIO, netdevice, interrupt and protocol headers, plus local `alx.h`, `hw.h`, and `reg.h`.

## Integration Points
`main.c` assigns `netdev->ethtool_ops = &alx_ethtool_ops`. Hardware programming is delegated to `hw.c` through helpers such as `alx_setup_speed_duplex()`, `alx_cfg_mac_flowcontrol()`, and `alx_update_hw_stats()`.

## Risks
The string order must exactly match `struct alx_hw_stats`; the file uses `BUILD_BUG_ON` for size but not semantic order. Link mode translation uses legacy advertised bitfields, so unsupported combinations must be rejected carefully. Stats access must hold `stats_lock` because hardware counters are accumulated into shared state.

## Test/Build Signals
Build signals include successful linkage to hardware helpers. Runtime checks include `ethtool`, `ethtool -s`, pause parameter changes, message level changes, and `ethtool -S` showing counters aligned with field names.

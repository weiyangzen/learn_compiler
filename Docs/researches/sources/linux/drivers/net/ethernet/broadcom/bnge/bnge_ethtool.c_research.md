# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_ethtool.c

## Purpose
This file implements ethtool support for BNGE netdevices. It reports driver and firmware identity, ring and port statistics, standard Ethernet MAC/PHY/control/pause/RMON statistics, link settings through shared link helpers, autoneg restart, and pause-parameter configuration.

## Important APIs/Data Structures
- `bnge_set_ethtool_ops()` installs BNGE ethtool operations on a netdevice.
- `bnge_ethtool_ops` wires link settings, driver info, link state, autoneg reset, pause settings, stats strings, raw stats, standard Ethernet stats, and RMON stats.
- Statistics string arrays and offset tables map firmware/software stats memory into ethtool names.
- `bnge_get_num_stats()`, `bnge_get_ethtool_stats()`, and `bnge_get_strings()` keep stat counts, values, and names in the same order.
- `bnge_nway_reset()`, `bnge_get_pauseparam()`, and `bnge_set_pauseparam()` manage autoneg and flow-control requests through HWRM link helpers.

## Control Flow
Netdevice setup calls `bnge_set_ethtool_ops()`. Ettool stat count requests compute dynamic counts from RX/TX ring counts, TPA support, port stats flags, extended stats sizes, and priority-to-COS validity. String and value callbacks iterate rings and port-stat arrays in matching order. Standardized stats callbacks read from the same software stats buffers when the corresponding flags are enabled. Pause configuration validates firmware/PHY capability, updates the requested link state, and sends HWRM pause changes when the interface is running; failures restore the old link settings.

## Dependencies
- Depends on Linux ethtool, ethtool netlink, PCI identity, and Ethernet helpers.
- Depends on BNGE core structures from `bnge.h`, netdevice-private `struct bnge_net`, stats layouts/macros from other BNGE headers, and link/HWRM helpers such as `bnge_get_link_ksettings()`, `bnge_set_link_ksettings()`, `bnge_get_link()`, `bnge_hwrm_set_link_setting()`, and `bnge_hwrm_set_pause()`.

## Integration Points
- Installed by BNGE netdevice initialization code outside this source file.
- Exposes firmware version fields populated by `bnge_core.c` and HWRM version discovery.
- Reads ring stats from NAPI/ring structures maintained by TX/RX code.
- Reads port and extended stats buffers maintained by resource/stat update code.
- Uses link state from BNGE link-management code.

## Risks
- Ettool names and values must remain exactly aligned; changes to count, string, or value ordering can corrupt user-visible stats.
- Dynamic firmware stat sizes are clamped to local arrays, but all backing buffers must still be allocated and refreshed correctly.
- Priority stats assume valid `pri2cos_idx[]` mappings when `pri2cos_valid` is set.
- Pause updates mutate cached link info and must roll back on failed HWRM calls to avoid stale software state.
- `bnge_nway_reset()` only acts when autoneg speed is enabled and the interface is running, so user expectations may differ on down interfaces.

## Test/Build Signals
- Build coverage requires ethtool netlink support and all BNGE link/stat macros.
- Runtime validation includes `ethtool -i`, `ethtool -S`, standard ethtool stats netlink queries, pause get/set, autoneg restart, and stats consistency before and after interface open/close.

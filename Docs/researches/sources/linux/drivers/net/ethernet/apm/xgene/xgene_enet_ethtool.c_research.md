# Research: sources/linux/drivers/net/ethernet/apm/xgene/xgene_enet_ethtool.c

## Purpose
- This file implements ethtool support for the original X-Gene Ethernet driver, including driver info, link settings, software/hardware stats, and pause-frame configuration.
- It exposes per-ring counters and extended MAC counters through standard ethtool callbacks.

## Important APIs/Data Structures
- `gstrings_stats` defines software statistic names and offsets, while `gstrings_extd_stats` defines hardware statistic names and register addresses.
- `xgene_extd_stats_init()` allocates the extended stats storage in `pdata->extd_stats`.
- `xgene_enet_set_ethtool_ops()` installs callbacks for drvinfo, link, link ksettings, stats, and pause parameters.

## Control Flow
- Probe installs ethtool ops early and later calls `xgene_extd_stats_init()` after hardware initialization.
- Stats retrieval copies per-ring software counters, calls `xgene_get_extd_stats()` to read MAC registers through `xgene_enet_rd_stat()`, and returns accumulated extended values.
- Pause parameter changes update `pdata->pause_autoneg`, `tx_pause`, and `rx_pause`, call MAC pause ops, and may trigger PHY autonegotiation.

## Dependencies
- Depends on `xgene_enet_main.h`, `xgene_enet_hw.h` statistic addresses, ring structures, and MAC ops.
- Uses Linux ethtool and PHY link-ksettings/pause APIs.

## Integration Points
- Consumes counters maintained by TX/RX datapath in `xgene_enet_main.c`.
- Calls hardware statistic readers from `xgene_enet_hw.c` and pause-control ops from the selected MAC implementation.
- Link settings depend on `ndev->phydev` when an external PHY is attached.

## Risks
- Offset-based software stats require the ring structure layout and counter types to remain consistent with the stats table.
- Pause changes span PHY and MAC state; partial failure during autonegotiation can leave requested and actual flow control out of sync.
- Extended stats allocation failure aborts probe after hardware resources have been initialized, so cleanup ordering matters.

## Test/Build Signals
- Runtime signals are `ethtool -S` showing per-ring and extended counters, link ksettings get/set behavior, and pause parameter changes affecting MAC/PHY flow control.
- Build signal is successful resolution of `xgene_enet_set_ethtool_ops()` and `xgene_extd_stats_init()` from `xgene_enet_main.c`.

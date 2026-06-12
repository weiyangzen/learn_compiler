# Research: sources/linux/drivers/net/ethernet/qualcomm/emac/emac-ethtool.c

## Purpose
This file provides ethtool support for the Qualcomm EMAC driver. It exposes debug message level, statistic names and values, ring sizing, pause configuration, PHY autoneg restart, selected register dumps, and one private flag controlling single-pause-frame mode.

## Important APIs and Data Structures
- `emac_set_ethtool_ops()` installs `emac_ethtool_ops` on a netdev.
- `emac_ethtool_stat_strings[]` defines the exported hardware statistic names, and `EMAC_STATS_LEN` determines the count.
- `emac_get_ethtool_stats()` locks `adpt->stats.lock`, calls `emac_update_hw_stats()`, and copies the stats block to ethtool output.
- `emac_get_ringparam()` and `emac_set_ringparam()` report and clamp RX/TX descriptor counts between EMAC min/max constants.
- `emac_get_pauseparam()` and `emac_set_pauseparam()` expose adapter flow-control settings.
- `emac_regs[]`, `emac_get_regs()`, and `emac_get_regs_len()` implement a small register snapshot with version `EMAC_REGS_VERSION`.
- Private flag `single-pause-mode` maps to `adpt->single_pause_mode`.

## Control Flow
Most getters read fields directly from `struct emac_adapter`. Setters update adapter state and, if the netdev is running, call `emac_reinit_locked()` so descriptor counts, pause behavior, or pause mode take effect in hardware. Link settings are delegated to PHYLIB through `phy_ethtool_get_link_ksettings()` and `phy_ethtool_set_link_ksettings()`, while `nway_reset` calls `genphy_restart_aneg()` when a PHY is attached.

## Dependencies
The file depends on Linux ethtool and PHY APIs plus EMAC driver definitions in `emac.h`. Register dump offsets are EMAC register constants, and stats copying assumes the `adpt->stats` layout matches `emac_ethtool_stat_strings[]`.

## Integration Points
The main EMAC probe path can call `emac_set_ethtool_ops()` after netdev allocation. Ring and pause setters integrate with the driver's restart path through `emac_reinit_locked()`. Register dumps read from `adpt->base`, the MMIO base used by the MAC implementation.

## Risks
The stats copy uses the beginning of `struct emac_stats` as a flat `u64` array; the order and count must stay synchronized with `emac_ethtool_stat_strings[]`. Ring setters clamp rather than reject out-of-range values, so user space may see adjusted values on a subsequent get. Register dump version must be increased when `emac_regs[]` changes so consumers can decode snapshots correctly.

## Test and Build Signals
Runtime signals include `ethtool -S` returning all named stats, `ethtool -g/-G` reporting and changing ring sizes with reinitialization when up, `ethtool -a/-A` reflecting pause settings, `ethtool -d` returning the selected register block, `ethtool --show-priv-flags` exposing `single-pause-mode`, and link setting operations passing through PHYLIB.

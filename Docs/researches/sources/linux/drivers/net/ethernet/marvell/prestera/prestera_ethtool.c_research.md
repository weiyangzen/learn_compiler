# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_ethtool.c

## Purpose

This file implements the Prestera `ethtool_ops` table. It translates between ethtool link settings and Prestera firmware link/FEC/port-type capabilities, exposes driver and firmware version information, reports cached hardware statistics, supports FEC configuration, and restarts copper autonegotiation.

## Important APIs and Data Structures

- `prestera_ethtool_ops` is the exported `struct ethtool_ops`.
- `port_link_modes[]` maps Prestera link mode indexes to ethtool link-mode bits, speed, duplex, and port type.
- `port_fec_caps[]` maps Prestera FEC modes to ethtool FEC flags and link-mode bits.
- `port_types[]` maps Prestera port types to ethtool port types and supported-media bits.
- `prestera_cnt_name[][]` maps `struct prestera_port_stats` fields to ethtool statistic names.
- `prestera_ethtool_get_drvinfo()` exposes driver name, bus info, and firmware version.
- `prestera_ethtool_get_link_ksettings()` and `prestera_ethtool_set_link_ksettings()` are the main link-mode query/configuration paths.
- `prestera_ethtool_get_fecparam()` and `prestera_ethtool_set_fecparam()` expose and configure FEC.
- `prestera_ethtool_get_stats()` copies cached hardware counters into the ethtool stats buffer.

## Control Flow

The get-link path starts by delegating to phylink when `port->phy_link` exists. Otherwise it clears ethtool bitmaps, sets autoneg state, translates supported Prestera link and FEC modes, adds supported media types, populates current speed/duplex from cached link state or firmware, exposes current port type, and optionally adds advertised and link-partner advertised modes. Copper TP ports also query MDIX state.

The set-link path also delegates to phylink for SFP/phylink-managed ports. For direct firmware-managed ports, it validates or changes port type, applies copper MDIX control when requested, translates ethtool advertised modes into Prestera bitmaps, then either enables firmware PHY autoneg through `prestera_port_autoneg_set()` or selects a fixed speed/duplex mode through `prestera_port_speed_duplex_set()`.

The FEC get path reads active FEC from firmware MAC mode and reports supported FEC from port capabilities. The FEC set path rejects changes while autoneg is enabled, chooses the first requested supported FEC mode, reads current MAC configuration, updates `cfg_mac.fec`, and writes it back through `prestera_port_cfg_mac_write()`.

Statistics are not fetched synchronously here; `get_ethtool_stats` copies `port->cached_hw_stats.stats`, which is maintained by the main driver's delayed stats worker.

## Dependencies

The file depends on kernel ethtool and netdevice APIs, core Prestera port structures from `prestera.h`, and firmware APIs from `prestera_hw.h`. It relies on the main driver for `prestera_port_autoneg_set()`, MAC config read/write helpers, cached hardware stats, and phylink setup.

## Integration Points

- The netdev setup in `prestera_main.c` assigns `dev->ethtool_ops = &prestera_ethtool_ops`.
- Link-mode and FEC setters call `prestera_hw_port_phy_mode_set()`, `prestera_hw_port_mac_mode_get()`, `prestera_hw_port_autoneg_restart()`, and main-driver config helpers.
- Cached stats are populated by `prestera_port_stats_update()` in `prestera_main.c`.
- Phylink-managed ports bypass most direct firmware link-setting logic by calling phylink ethtool helpers.

## Risks

- Link-mode translation depends on `PRESTERA_LINK_MODE_MAX`, `PRESTERA_PORT_FEC_MAX`, and firmware capability bit positions matching the static tables exactly.
- `prestera_port_type_set()` mutates `port->caps.type` locally and disables autoneg; changing media type without full hardware capability validation can create subtle state mismatches.
- FEC setting is disabled under autoneg and chooses the first supported requested bit, which may not match user preference if multiple bits are supplied.
- Stats are cached, so ethtool statistics can lag behind hardware by the delayed worker interval or be stale when the carrier is down.
- Remote link partner and MDIX queries log warnings and fall back to defaults if firmware requests fail.

## Test and Build Signals

- Build signal is successful compilation of the exported `prestera_ethtool_ops` and all ethtool link-mode bit names.
- Runtime tests should cover `ethtool -i`, `ethtool <dev>`, `ethtool -s` for autoneg/fixed speeds, `ethtool --show-fec`, `ethtool --set-fec`, `ethtool -S`, and `ethtool -r` on copper ports.
- Regression tests should include phylink-managed SFP ports and non-phylink firmware-managed ports.
- Error-path validation should test unsupported advertised modes, unsupported FEC, FEC while autoneg is on, and invalid port-type changes.

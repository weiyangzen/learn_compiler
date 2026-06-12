# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_link.c

## Purpose
`bnge_link.c` translates BNGE firmware PHY/link state into Linux ethtool link settings and translates user ethtool link requests back into HWRM PHY configuration fields. It also reports link changes, tracks module status, maps firmware speeds/signal modes/media to ethtool modes, handles FEC reporting, and converts async link events into service-task work bits.

## Important APIs/Data Structures
- `bnge_init_ethtool_link_settings()` initializes cached user-facing link settings from firmware `bnge_link_info`.
- `bnge_probe_phy()` queries PHY capabilities, updates netdev `IFF_SUPP_NOFCS`, optionally fetches current link, and seeds ethtool settings.
- `bnge_hwrm_set_link_common()` and `bnge_hwrm_set_pause_common()` fill common `HWRM_PORT_PHY_CFG` fields for speed/autoneg and pause configuration.
- `bnge_update_phy_setting()` compares cached user settings with firmware state and applies link or pause changes as needed.
- `bnge_get_link_ksettings()` and `bnge_set_link_ksettings()` implement ethtool link get/set behavior.
- Mapping tables include `bnge_phy_types`, `bnge_link_modes`, and firmware-speed masks for NRZ, PAM4, and PAM4_112 modes.

## Control Flow
On probe, PHY qcaps and link qcfg populate `bd->link_info`, then ethtool cache fields are derived. On open or retry, `bnge_update_phy_setting()` refreshes link state, detects pause/speed/autoneg drift, and sends either full link setting or pause-only HWRM commands. Link async events set service-task bits; the service task later refreshes capabilities or link state and may reinitialize ethtool settings. Ettool get builds supported/advertised/lp_advertising masks from firmware speed masks, media type, FEC config, and active link mode. Ettool set validates autoneg or forced speed/lanes, updates cached settings, and sends firmware config if the interface is running.

## Dependencies
- Depends on `bnge.h` for device/net structures, flags, logging, and service-task state.
- Uses `bnge_link.h` for link state structures, speed/FEC constants, and public prototypes.
- Uses `bnge_hwrm_lib.h` for `bnge_hwrm_phy_qcaps()`, `bnge_update_link()`, and PHY config sends.
- Uses Linux ethtool linkmode helpers, netdevice carrier APIs, and HSI PHY constants.

## Integration Points
- `bnge_netdev_alloc()` calls `bnge_probe_phy()` before netdev registration.
- `bnge_open_core()` calls `bnge_update_phy_setting()` and schedules retry on failure.
- `bnge_sp_task()` responds to link async events using `bnge_hwrm_phy_qcaps()`, `bnge_update_link()`, and `bnge_init_ethtool_link_settings()`.
- Ettool operations registered elsewhere call `bnge_get_link_ksettings()`, `bnge_set_link_ksettings()`, and `bnge_get_link()`.
- HWRM link send functions in `bnge_hwrm_lib.c` call the common request-fill helpers in this file.

## Risks
- Speed mapping is dense and media/signal-mode dependent; missing table entries report unknown link modes even when firmware reports a valid link.
- Forced speed validation must match firmware support masks and lane counts; wrong matching can reject valid modes or program invalid firmware speed constants.
- Autoneg advertised speed fallback to default speeds is needed when user advertising mask is empty; mishandling can advertise no speeds.
- Link/pause updates run under netdev locking in service task and open paths; HWRM delays or retries can affect interface responsiveness.
- Firmware may report zero supported autoneg speeds when no module is installed; the code preserves old support to avoid empty advertisement, which can hide stale support until a later qcaps update.

## Test/Build Signals
- Build requires current ethtool link mode constants for 50G through 800G and FEC modes.
- Ettool tests should cover autoneg enable/disable, forced 50/100/200/400/800G speeds, lane selection, unsupported lane errors, pause autoneg, and FEC reporting.
- Runtime link tests should validate carrier transitions, link log messages, module warning paths, and service-task handling of link speed/config/status events.
- Regression signals include `unsupported speed`, missing link mode output, repeated PHY retry warnings, or link state not matching carrier state.

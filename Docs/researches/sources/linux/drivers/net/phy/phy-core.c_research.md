# Research: sources/linux/drivers/net/phy/phy-core.c

## Purpose
`phy-core.c` contains low-level, reusable PHY library helpers shared by the runtime state machine, PHY device probing, package support, and individual PHY drivers. It centralizes speed/duplex string conversion, interface capability limits, device-tree policy parsing, autonegotiation result resolution, downshift detection, MMD access, register read-modify-write helpers, and paged-register locking.

## Important APIs/Data Structures
- `struct phy_device`: primary state holder for supported/advertising masks, link partner masks, speed, duplex, pause state, MDIO bus, driver callbacks, and optional ports.
- `struct phy_port`: per-port supported masks are also clamped by `__set_phy_supported()`.
- `struct link_capabilities`: returned by `phy_caps_lookup*()` and used to map linkmode masks to speed/duplex outcomes.
- Public helpers include `phy_speed_to_str()`, `phy_duplex_to_str()`, `phy_rate_matching_to_str()`, `phy_fix_phy_mode_for_mac_delays()`, `phy_interface_num_ports()`, `phy_set_max_speed()`, `phy_resolve_aneg_linkmode()`, `phy_check_downshift()`, `phy_read_mmd()`, `phy_write_mmd()`, `phy_modify*()`, and paged accessors.
- Internal helpers include `of_set_phy_supported()`, `of_set_phy_eee_broken()`, `of_set_phy_timing_role()`, and `phy_speed_down_core()`.

## Control Flow
Capability limiting starts in `phy_set_max_speed()` or `of_set_phy_supported()`, which call `__set_phy_supported()` to prune both `phydev->supported` and every attached `phy_port->supported`, then refresh advertising when called through the public API.

Autonegotiation resolution intersects `phydev->lp_advertising` with `phydev->advertising`, asks `phy_caps_lookup_by_linkmode()` for the best common mode, writes `phydev->speed` and `phydev->duplex`, then resolves pause through `phy_resolve_aneg_pause()`. Downshift detection repeats the common-mask lookup and compares the negotiated speed against the driver-reported actual speed.

MMD access chooses direct Clause 45 bus operations for C45 PHYs and otherwise programs the C22 indirect MMD control/data registers. Public `phy_read_mmd()` and `phy_write_mmd()` take the MDIO bus lock; unlocked `__phy_read_mmd()` and `__phy_write_mmd()` are for callers already holding it or operating in controlled contexts.

Paged register helpers follow a strict save/select/restore pattern: lock and read current page, optionally switch page, perform the caller's read/write/modify, restore the old page if valid, then release the bus lock while preserving the earliest error.

## Dependencies
- Linux PHY, MDIO, OF, ethtool linkmode, and `phy_port` interfaces.
- Local `phy-caps.h` provides link capability lookup and pruning.
- Local `phylib.h` exposes MMD helpers to package code; `phylib-internal.h` exposes internal helpers to `phy.c` and `phy_device.c`.
- Device-tree properties parsed here include `max-speed`, `eee-broken-*`, and `timing-role`.

## Integration Points
- `phy_device.c` calls OF policy helpers during probe and uses the string helpers for diagnostics.
- `phy.c` relies on `phy_speed_down_core()`, downshift detection, and autonegotiation resolution.
- `phy_package.c` reuses `mmd_phy_read()` and `mmd_phy_write()` for package-relative MMD access.
- MAC and PHY drivers call the exported read/modify/page helpers when implementing device-specific register programming.

## Risks
- The `BUILD_BUG_ON_MSG()` in `phy_speed_to_str()` signals that new ethtool link modes require synchronized updates; missing cases produce misleading "Unsupported" strings.
- MMD devad validation uses `devad > 32`, so callers must still supply valid MDIO MMD addresses; incorrect callers can hit bus-specific failures.
- Paged helpers require callers to always invoke `phy_restore_page()` after `phy_save_page()` or `phy_select_page()`; otherwise the MDIO bus lock remains held.
- Device-tree constraints mutate supported masks early, so overly broad or incorrect DT properties can silently reduce advertised capabilities.

## Test/Build Signals
- Build coverage should include `CONFIG_OF_MDIO` enabled and disabled because OF helpers become no-ops without it.
- Runtime signals include downshift warnings, unknown timing-role warnings, and MDIO read/write error returns.
- Useful tests exercise MMD direct/indirect access, paged register restore on failures, `max-speed` clamping across PHY ports, and autonegotiation resolution for pause and full/half duplex modes.

# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpaa2-mac.c

## Purpose

`dpaa2-mac.c` is the shared DPAA2 DPMAC/phylink support library used by DPAA2 Ethernet and switch ports. It opens DPMAC MC objects, discovers firmware/device-tree or ACPI nodes, maps DPMAC protocol/link modes to Linux PHY interface modes, creates optional Lynx PCS and SerDes PHY integration, drives phylink callbacks, starts/stops link management, and exposes MAC hardware statistics to ethtool.

## Important APIs and Data Structures

- Public exported functions include `dpaa2_mac_open()`, `dpaa2_mac_close()`, `dpaa2_mac_connect()`, `dpaa2_mac_disconnect()`, `dpaa2_mac_start()`, `dpaa2_mac_stop()`, and multiple `dpaa2_mac_get_*_stats()` helpers.
- `struct dpaa2_mac` state is declared in `dpaa2-mac.h` and populated with DPMAC attributes, API version, features, firmware node, phylink config, PCS, SerDes PHY, and DMA-backed stat bundles.
- `struct dpmac_counter` maps DPMAC counter IDs to either unstructured ethtool stat names or offsets inside standardized ethtool stats structures.
- Feature bits are detected by DPMAC API version: protocol change, bundled stats, and standardized stats.
- `dpaa2_mac_phylink_ops` implements `mac_select_pcs`, `mac_config`, `mac_link_up`, and `mac_link_down`.

## Control Flow

`dpaa2_mac_open()` opens the DPMAC object, reads attributes and API version, detects feature support, locates the matching firmware node, assigns the netdevice OF node, and allocates DMA buffers for bundled/stat-standard counter reads when supported.

`dpaa2_mac_connect()` requires the firmware node, determines the interface mode from firmware or DPMAC attributes, optionally obtains and initializes a SerDes PHY when runtime protocol change is supported, rejects unsupported fixed-link RGMII delay requests, creates a PCS for non-RGMII PHY/backplane links, initializes phylink capabilities and supported interfaces, creates phylink, and connects the PHY under RTNL.

Phylink callbacks update DPMAC link state through `dpmac_set_link_state()`. `mac_config` also programs DPMAC protocol and SerDes mode when runtime protocol change is available. Link up/down callbacks update state, rate, duplex, and pause bits.

Start/stop power the SerDes PHY around `phylink_start()`/`phylink_stop()`. Disconnect tears down phylink, PCS, and SerDes references. Close frees DMA stat buffers and closes the DPMAC handle.

Statistics use bundled DMA queries when supported. Standardized stats call `dpmac_get_statistics()` with prebuilt counter-index DMA memory and transfer values into ethtool structures by offset. Legacy ethtool stats fall back to one-by-one `dpmac_get_counter()` reads when bundled stats are unavailable or fail.

## Dependencies

The file depends on ACPI/OF firmware-node helpers, phylink, phylink PCS, Lynx PCS, generic PHY/SerDes APIs, Linux DMA noncoherent allocation, ethtool stat structures, local `dpmac` command headers, and `dpaa2-eth.h` for `DPAA2_ETH_MFL` in RMON ranges.

## Integration Points

- `dpaa2-eth.c` creates `struct dpaa2_mac`, opens/connects it for a DPNI endpoint, starts/stops it during netdevice open/stop, and disconnects it during endpoint changes or removal.
- `dpaa2-switch-ethtool.c` and switch port code reuse the same MAC helpers for switch ports.
- `dpaa2-ethtool.c` calls the stat and link-related helpers through the MAC object when present.
- Firmware/device descriptions under `dpmacs` or ACPI child nodes provide DPMAC IDs, PHY modes, PCS handles, and SerDes phandles.

## Risks

- Firmware node discovery spans OF and ACPI; missing or delayed parent fwnode setup can defer probe or produce no MAC integration.
- Runtime protocol change requires both DPMAC firmware support and a SerDes PHY driver that validates and applies requested modes.
- Fixed-link RGMII delay modes are rejected because the MAC cannot insert delays without a PHY.
- Stats DMA buffers are optional; callers must tolerate missing values or fallback paths.
- Phylink lifecycle requires RTNL for PHY connect/disconnect and netdevice open/stop assertions for start/stop.

## Test and Build Signals

- Build signals require phylink, PCS Lynx, PHY, OF/ACPI, and DPMAC command APIs.
- Runtime validation should cover DPMAC open/close, OF and ACPI node matching, PHY and fixed-link connections, SerDes-supported protocol changes, PCS creation, link up/down propagation to MC firmware, pause/duplex/speed reporting, and stat reads on firmware with and without bundled/standard stats.
- Regression signals include no leaked firmware-node references, no DMA stat allocation leaks, correct fallback to `dpmac_get_counter()`, and no phylink errors during endpoint connect/disconnect.

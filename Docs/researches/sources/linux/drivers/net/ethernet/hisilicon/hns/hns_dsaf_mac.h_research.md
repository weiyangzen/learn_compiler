# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_dsaf_mac.h

## Purpose

This header defines the shared MAC-layer contract for HNS DSAF. It contains MAC mode/speed/interface enums, MTU and pause constants, MAC address classifiers, statistics layouts, per-port control blocks, backend driver callbacks, and public MAC APIs consumed by the AE adapter and DSAF core.

## Important APIs/Data Structures

- `enum mac_speed`, `enum mac_intf`, `enum mac_mode`, and `enum mac_commom_mode` describe link speeds, PHY-facing interfaces, combined MAC modes, and RX/TX enable modes.
- `struct mac_statistics` and `struct mac_hw_stats` describe hardware statistics exposed by GMAC/XGMAC backends and aggregated by higher layers.
- `struct mac_params` carries backend initialization parameters.
- `struct mac_info` carries runtime port state such as speed, duplex, autoneg, pause, loopback, promisc, and enable flags.
- `struct hns_mac_cb` is the central per-port state object for DSAF device linkage, firmware nodes, register bases, regmaps, LED state, address entries, PHY state, link state, and hardware stats.
- `struct mac_driver` is the backend callback table for GMAC/XGMAC initialization, enable/disable, link adjustment, loopback, frame length, pause, stats, register dump, promisc, and FIFO drain.
- Public functions include lifecycle (`hns_mac_init()`, `hns_mac_uninit()`), link/control, address filtering, stats, register dump, LED, promisc, and FIFO-drain APIs.

## Control Flow

- Firmware and DSAF configuration create `hns_mac_cb` objects, then `hns_mac_init_ex()` chooses a backend and stores it in `mac_cb->priv.mac`.
- The generic MAC API wrappers retrieve the backend with `hns_mac_get_drv()` and dispatch to `struct mac_driver` callbacks.
- Address filter operations use `struct mac_entry_idx` for per-VF remembered unicast state and DSAF table APIs for hardware programming.
- Mode helper macros split or combine interface and speed portions of `enum mac_mode`.

## Dependencies

- Includes Linux VLAN, kernel, PHY, and regmap headers.
- Includes `hns_dsaf_main.h`, which also forward-declares and consumes `struct hns_mac_cb`; this creates a tightly coupled MAC/DSAF header relationship.
- Depends on HNAE enums through `hns_dsaf_main.h` and `hnae.h`.
- Backend declarations include `hns_gmac_config()` and `hns_xgmac_config()`.

## Integration Points

- `hns_dsaf_mac.c` implements the public functions and wrapper behavior declared here.
- `hns_dsaf_gmac.c` and the XGMAC backend populate `struct mac_driver`.
- `hns_ae_adapt.c` relies on this header for MAC operations behind HNAE callbacks.
- `hns_dsaf_misc.c` manipulates `hns_mac_cb` fields for CPLD, SFP, serdes, reset, and PHY-interface handling.

## Risks

- `struct mac_hw_stats` is shared by multiple backends with comments marking backend-specific fields; callers must know which counters are meaningful.
- `MAC_IS_*` macros assume byte-addressable pointers and direct indexing, so callers must pass valid six-byte Ethernet addresses.
- `hns_mac_get_drv()` casts opaque private storage with no runtime validation.
- Header coupling with `hns_dsaf_main.h` can make include-order or circular-dependency changes fragile.
- The misspelled `mac_commom_mode` name is part of the local API and would require broad edits to correct.

## Test/Build Signals

- Build signal: all listed HNS DSAF files compile against these structure and callback definitions.
- ABI signal: backend `get_sset_count()`, `get_strings()`, and `get_ethtool_stats()` must agree on `struct mac_hw_stats` offsets.
- Lifecycle signal: every initialized `hns_mac_cb` should have `priv.mac` set to a backend `struct mac_driver`.
- Control signal: MTU bounds, pause support, and autoneg restrictions are enforced by the implementation using constants from this header.

# Research: sources/linux/drivers/net/usb/asix_devices.c

## Purpose
`asix_devices.c` is the main device-specific implementation and USB registration unit for ASIX AX8817X USB 2.0 Ethernet adapters. It supports AX88172, AX88772/AX88772A/B, AX88178, and many branded products through one usbnet-based `asix` module, using shared helpers from `asix_common.c` and the AX88172A implementation from `ax88172a.c`.

## Important APIs/Data Structures
- `asix_status()` parses interrupt URBs for link changes on legacy devices.
- AX88172 uses `ax88172_bind()`, `ax88172_link_reset()`, `ax88172_netdev_ops`, and `ax88172_ethtool_ops`.
- AX88772 uses `struct asix_common_private`, `ax88772_bind()`, `ax88772_reset()`, phylink setup, MDIO bus registration, and `ax88772_netdev_ops`.
- AX88178 uses legacy MII operations, external PHY initialization, jumbo MTU support, `ax88178_reset()`, `ax88178_link_reset()`, and `ax88178_change_mtu()`.
- Multiple `struct driver_info` records describe per-chip/per-product bind, reset, link, flags, RX/TX fixups, and data quirks.
- The `products[]` USB ID table maps vendor/product IDs to those driver-info records, and `asix_driver` registers with usbnet probe/disconnect plus ASIX PM callbacks.

## Control Flow
USB probe enters `usbnet_probe()`, which dispatches to the selected `driver_info->bind`. AX88172 bind toggles product-specific GPIO bytes, configures RX control, reads the MAC, initializes legacy MII, reads the PHY address, sets netdev/ethtool ops, and starts autonegotiation. AX88772 bind allocates private state, reads MAC from platform, EEPROM, or node ID, selects embedded/external PHY, reads chip code, runs the correct hardware reset sequence, sets ASIX framing URB size, creates an MDIO bus, creates phylink, connects the PHY, and holds a PM usage reference to block autosuspend. AX88178 bind reads MAC and PHY address, configures GMII-capable legacy MII, sets MTU limits, performs initial reset pulses, sets framing URB size, and allocates common private RX state.

Link control differs by family. AX88172 and AX88178 use legacy MII helpers and write medium-mode registers in link-reset callbacks. AX88772 uses phylink `mac_link_up/down` to write medium mode and notify usbnet. Suspend/resume delegates to private callbacks when present, with AX88772 stopping/resuming phylink around MAC reset.

The USB ID table chooses the right path for many branded devices. Module registration uses `module_usb_driver(asix_driver)`.

## Dependencies
This file depends on `asix.h`, usbnet, MII helpers, phylib/phylink, runtime PM, CRC32 through shared multicast helpers, net selftests for AX88772 ethtool self-test, and `ax88172a_info` from `ax88172a.c`. Kconfig selects `PHYLINK`, and the Makefile links this file with `asix_common.o` and `ax88172a.o`.

## Integration Points
The file is the ASIX module's public USB registration point. It integrates with usbnet via `struct driver_info`, with ethtool for link settings, WOL, EEPROM, pause params, and selftests, with phylink/phylib for PHY control, and with runtime PM through `supports_autosuspend` plus manual PM usage references for AX88772.

## Risks
Hardware reset sequences are chip-specific and timing-sensitive. Runtime PM locking is explicitly called out as fragile; the code blocks autosuspend for AX88772 to avoid RTNL/USB PM lock interactions. AX88178 has complex EEPROM/PHY mode and LED programming that can fail depending on external PHY. `ax88172_link_reset()` appears to use `mode |= ~AX88172_MEDIUM_FD` for half duplex, which is suspicious because it sets many bits rather than clearing full-duplex. Device ID table changes can bind incompatible hardware to the wrong reset path.

## Test/Build Signals
Build signals include successful composite `asix.o` linkage and USB alias generation. Runtime tests should cover representative AX88172, AX88772B, AX88178, and AX88172A devices; MAC read fallbacks; phylink attach/detach; link up/down; suspend/resume; multicast and EEPROM ethtool operations; MTU changes for AX88178; USB disconnect during PM; and product-specific IDs in `products[]`.

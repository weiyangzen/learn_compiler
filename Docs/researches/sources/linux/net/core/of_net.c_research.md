# Research: sources/linux/net/core/of_net.c

## Purpose
`of_net.c` provides Open Firmware/device-tree helpers for network devices. It resolves PHY interface mode strings and extracts MAC addresses from common device-tree properties or NVMEM.

## Important APIs/Data Structures
- `of_get_phy_mode()` parses `phy-mode` or `phy-connection-type` into `phy_interface_t`.
- `of_get_mac_address_nvmem()` reads a MAC address through a platform device's NVMEM lookup or an OF NVMEM cell named `mac-address`.
- `of_get_mac_address()` tries `mac-address`, `local-mac-address`, obsolete `address`, then NVMEM.
- `of_get_ethdev_address()` writes a resolved MAC address into `struct net_device` with `eth_hw_addr_set()`.
- `of_get_mac_addr()` is the internal property reader and validator.

## Control Flow
PHY mode lookup initializes the output as `PHY_INTERFACE_MODE_NA`, reads the preferred property names in order, and scans `PHY_INTERFACE_MODE_MAX` strings with case-insensitive comparison. MAC lookup validates each property for exact `ETH_ALEN` length and `is_valid_ether_addr()`, rejecting all-zero addresses. NVMEM lookup first tries a platform-device-bound lookup and falls back to reading an OF cell directly, validating length and address before copying.

## Dependencies
The file depends on OF property APIs, platform-device lookup, PHY mode string helpers, Ethernet address validation, NVMEM consumer APIs, and netdevice address setters.

## Integration Points
Network drivers that are probed from device tree call these helpers during probe to configure PHY interface mode and device MAC address. The helpers are exported with `EXPORT_SYMBOL_GPL()` or `EXPORT_SYMBOL()` for broad driver use.

## Risks
The `address` fallback is intentionally compatibility-oriented and can conflict with its historical register-address meaning. NVMEM lookup via platform device takes and drops a device reference, while direct cell reads must free allocated cell data. Invalid or all-zero MAC addresses are rejected, so bootloader-populated properties must be correct.

## Test/Build Signals
Runtime signals include successful parse of `phy-mode`/`phy-connection-type`, ordered MAC fallback behavior, valid NVMEM cell reads, and drivers observing `eth_hw_addr_set()` updates. Build signals are exported OF helper symbols used by network drivers.

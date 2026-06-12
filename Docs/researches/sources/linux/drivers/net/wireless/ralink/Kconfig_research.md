# Research: sources/linux/drivers/net/wireless/ralink/Kconfig

## Purpose
This Kconfig file introduces the top-level Ralink wireless vendor menu and conditionally includes the rt2x00 driver-family configuration.

## Important APIs/data structures
- `config WLAN_VENDOR_RALINK` is a boolean menu gate labeled "Ralink devices" and defaults to `y`.
- The `if WLAN_VENDOR_RALINK` block sources `drivers/net/wireless/ralink/rt2x00/Kconfig`.

## Control flow
Kernel configuration flow first asks whether to show Ralink device options. When enabled, the rt2x00 submenu and its individual driver/library symbols become visible. When disabled, the downstream Ralink questions are skipped without directly changing already unrelated kernel code.

## Dependencies
This file depends on the broader wireless Kconfig hierarchy including it from the vendor section. It has no direct build dependencies beyond the sourced `rt2x00/Kconfig`.

## Integration points
- The top-level wireless Kconfig tree uses this vendor gate to organize driver selection.
- `sources/linux/drivers/net/wireless/ralink/Makefile` builds the `rt2x00/` directory based on `CONFIG_RT2X00`, which is defined in the sourced file.

## Risks
- If this file is not sourced by the parent wireless Kconfig, no Ralink drivers are selectable.
- If `WLAN_VENDOR_RALINK=n`, downstream symbols are hidden from normal menu configuration.
- The help text notes that this vendor gate only controls configurator visibility, which can be misunderstood as a direct driver build switch.

## Test/build signals
- `make menuconfig` or `scripts/kconfig/conf` should show a "Ralink devices" vendor menu.
- Selecting Ralink and an rt2x00 driver should produce `CONFIG_RT2X00*` symbols consumed by the Makefiles.
- Kconfig lint/build signals include successful parsing of the sourced `rt2x00/Kconfig`.

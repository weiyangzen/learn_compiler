# Research: sources/linux/drivers/net/ethernet/fungible/Kconfig

## Purpose
Defines the top-level Kconfig menu and common core symbol for Fungible network drivers. It gates the vendor submenu and sources the Ethernet-specific Kconfig.

## Important APIs/Data Structures
- `config NET_VENDOR_FUNGIBLE` is a boolean vendor menu entry defaulting to `y`.
- `config FUN_CORE` is a tristate internal/common-service module that selects `SBITMAP`.
- `source "drivers/net/ethernet/fungible/funeth/Kconfig"` brings in the Ethernet driver option when the vendor menu is enabled.

## Control Flow
Kconfig shows Fungible card questions only if `NET_VENDOR_FUNGIBLE` is enabled. `FUN_CORE` is selected by downstream drivers rather than presented with a prompt. When `FUN_ETH` is selected in the sourced file, Kconfig selects `FUN_CORE`, which then drives the shared `funcore` build.

## Dependencies
Direct dependency is the broader networking Kconfig hierarchy. `FUN_CORE` selects `SBITMAP` because `fun_dev.c` uses `sbitmap_queue` for admin-command tags.

## Integration Points
Feeds `sources/linux/drivers/net/ethernet/fungible/Makefile`, where `CONFIG_FUN_CORE` adds `funcore/` and `CONFIG_FUN_ETH` adds `funeth/`.

## Risks
Because `FUN_CORE` has no prompt, it relies on all consumers selecting it correctly. The vendor switch only controls configurator visibility; setting it to `n` does not express hardware support directly. Any new Fungible subdriver must source its Kconfig under this guard and select/depends on the core as needed.

## Test/Build Signals
Menuconfig should show the vendor entry by default and hide `funeth` when disabled. Enabling `CONFIG_FUN_ETH=m/y` should automatically set `CONFIG_FUN_CORE=m/y` and `CONFIG_SBITMAP`, causing both the core and Ethernet subdirectories to build.

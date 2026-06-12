# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/Kconfig

## Purpose
`Kconfig` defines the build-time configuration menu for the legacy `rtlwifi` mac80211-based Realtek driver family. It exposes user-selectable PCIe and USB device drivers and hidden common symbols that pull in shared core, bus, chip-common, and Bluetooth coexistence support.

## Important APIs/Data Structures
The top-level `menuconfig RTL_CARDS` depends on `MAC80211` and either `PCI` or `USB`. Device symbols include `RTL8192CE`, `RTL8192SE`, `RTL8192DE`, `RTL8723AE`, `RTL8723BE`, `RTL8188EE`, `RTL8192EE`, `RTL8821AE`, `RTL8192CU`, and `RTL8192DU`. Hidden common symbols include `RTLWIFI`, `RTLWIFI_PCI`, `RTLWIFI_USB`, `RTL8192C_COMMON`, `RTL8192D_COMMON`, `RTL8723_COMMON`, and `RTLBTCOEXIST`.

`RTLWIFI_DEBUG` is a visible boolean tied to `RTLWIFI` and defaults to enabled, allowing runtime debug-level module options in this driver family.

## Control Flow
Kconfig selection flow starts with `RTL_CARDS`; selecting an individual device driver selects `RTLWIFI` plus the relevant bus layer and common chip/coexistence support. PCIe devices select `RTLWIFI_PCI`, USB devices select `RTLWIFI_USB`, 8192C/8192D variants select their common directories, and selected Bluetooth-capable chips select `RTLBTCOEXIST`.

## Dependencies
The file depends on kernel Kconfig semantics and upstream wireless options. `RTLWIFI` selects `FW_LOADER`, so firmware loading support is included whenever the common rtlwifi core is built. Individual drivers depend on the appropriate bus capability, `PCI` or `USB`.

## Integration Points
This file integrates with the directory `Makefile`, which maps the selected symbols to module objects and subdirectories. It also controls whether the `btcoexist` build is entered through `CONFIG_RTLBTCOEXIST` and whether common code like `rtl8192c/`, `rtl8192d/`, or `rtl8723com/` is compiled.

## Risks
Incorrect `select` relationships can create missing symbols at link time or build unused code. Because hidden common symbols default to `y` under certain device dependencies, a new device entry must select all required common and bus layers. Bluetooth coexistence is opt-in by chip selection; omitting `RTLBTCOEXIST` for a chip that calls coexistence hooks would break builds or runtime behavior.

## Test/Build Signals
Useful checks are Kconfig matrix builds: PCI-only, USB-only, mixed built-in, and module configurations for each visible driver. Successful signals include generated modules with the documented names and no unresolved references from common, bus, or coexistence code. `RTLWIFI_DEBUG=n` should also compile cleanly.

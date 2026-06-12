# Research: sources/linux/drivers/net/usb/Kconfig

## Purpose
This Kconfig file defines the configuration menu for Linux USB networking drivers. It gates the common `usbnet` framework, individual vendor/device minidrivers, WWAN and CDC protocol drivers, and the ASIX/Aquantia options researched in this group.

## Important APIs/Data Structures
- `menuconfig USB_NET_DRIVERS` is the top-level tristate for USB network adapters, depending on `USB && NET`.
- `config USB_USBNET` enables the multi-purpose `usbnet` framework used by many minidrivers.
- `config USB_NET_AX8817X` enables the ASIX AX88xxx USB 2.0 driver and selects `CRC32`, `PHYLINK`, and `AX88796B_PHY`, while implying `NET_SELFTESTS`.
- `config USB_NET_AX88179_178A` covers a separate ASIX USB 3.x gigabit driver outside this work item's source files.
- `config USB_NET_AQC111` enables Aquantia AQtion USB 5/2.5GbE support and selects `CRC32`.
- Many CDC, RNDIS, QMI, SMSC, Realtek, and other device configs depend on `USB_USBNET` and select protocol-specific helper drivers.

## Control Flow
The top-level menu is visible only when USB networking is meaningful. Inside it, each `config` stanza contributes a symbol that the Makefile consumes through `obj-$(CONFIG_...)`. Dependencies prevent drivers from being enabled without USB, NET, or `USB_USBNET` as appropriate. `select` clauses pull in build-time support libraries or PHY drivers needed by the selected hardware driver.

For this group, enabling `USB_NET_AX8817X` causes the composite `asix.o` object to build from `asix_devices.o`, `asix_common.o`, and `ax88172a.o`. Enabling `USB_NET_AQC111` builds `aqc111.o`. Both rely on `USB_USBNET` for probe, disconnect, URB, and common netdevice operations.

## Dependencies
The file depends on broader kernel Kconfig symbols such as `USB`, `NET`, `MII`, `PHYLIB`, `PHYLINK`, `CRC32`, `USB_WDM`, `TTY`, `RFKILL`, and CDC-related options. It is paired with `drivers/net/usb/Makefile`, where symbols become compiled objects.

## Integration Points
This file integrates the USB networking drivers into kernel configuration UIs and build dependency resolution. Help text names module outputs such as `usbnet`, `aqc111`, and related driver modules. Symbols referenced here are consumed by Makefiles, C preprocessor `IS_ENABLED()` checks elsewhere, and distribution kernel config policies.

## Risks
Incorrect `depends on` or `select` relationships can produce link failures or drivers that build without required PHY/protocol support. Overusing `select` can force dependencies unexpectedly, while missing `default` values changes legacy configuration behavior. The ASIX option selects `PHYLINK` because current AX88772 paths use phylink; dropping it would break build or runtime link management. Help text may drift from actual device IDs supported in C tables.

## Test/Build Signals
Build validation should include `USB_NET_DRIVERS=m`, `USB_USBNET=m`, `USB_NET_AX8817X=m`, and `USB_NET_AQC111=m`, plus built-in variants. `oldconfig`/`menuconfig` should expose symbols correctly, and `make drivers/net/usb/` should produce `asix.ko` and `aqc111.ko` when requested. Kconfig warnings about unmet direct dependencies or recursive selects are important failure signals.

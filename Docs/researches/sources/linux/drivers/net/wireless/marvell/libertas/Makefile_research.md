# Research: sources/linux/drivers/net/wireless/marvell/libertas/Makefile

## Purpose
This Makefile builds the Libertas common driver object and its bus-specific modules. It aggregates cfg80211, command, debugfs, ethtool, main, RX/TX, firmware, and optional mesh code into `libertas.o`.

## Important APIs/Data Structures
`libertas-y` lists common objects: `cfg.o`, `cmd.o`, `cmdresp.o`, `debugfs.o`, `ethtool.o`, `main.o`, `rx.o`, `tx.o`, and `firmware.o`. `libertas-$(CONFIG_LIBERTAS_MESH)` conditionally adds `mesh.o`. Transport object lists map USB to `usb8xxx-objs`, CF to `libertas_cs-objs`, SDIO to `libertas_sdio-objs`, and SPI to `libertas_spi-objs`.

## Control Flow
Kbuild combines the object lists based on configuration. `obj-$(CONFIG_LIBERTAS)` emits `libertas.o`; enabled transport symbols emit `usb8xxx.o`, `libertas_sdio.o`, and `libertas_spi.o`.

## Dependencies
The file depends on Libertas Kconfig symbols and on the listed C files. It also assumes transport source files provide module entry points that link against exported common Libertas symbols.

## Integration Points
This is the build integration point for all Libertas files covered in this work item. The common object contains cfg80211, command, firmware, debugfs, and ethtool functionality, while bus modules call into it for card lifecycle and command handling.

## Risks
Forgetting to add a common object breaks link resolution for transport modules. Mesh support is conditional, so references to mesh helpers must be guarded or have stubs. The CF object list is present even though no `obj-$(CONFIG_...)` line for it appears in this file, so any CF build wiring must come from elsewhere or be intentionally absent in this snapshot.

## Test/Build Signals
Build signals are successful `libertas.o` linkage with and without `CONFIG_LIBERTAS_MESH`, plus transport module builds for `CONFIG_LIBERTAS_USB`, `CONFIG_LIBERTAS_SDIO`, and `CONFIG_LIBERTAS_SPI`.

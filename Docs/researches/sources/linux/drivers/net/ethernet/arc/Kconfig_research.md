# Research: sources/linux/drivers/net/ethernet/arc/Kconfig

## Purpose
This Kconfig file defines configuration switches for ARC-family Ethernet drivers. It introduces the vendor menu gate and the ARC EMAC core/Rockchip glue selections.

## Important APIs/Data Structures
Important symbols are `NET_VENDOR_ARC`, `ARC_EMAC_CORE`, and `EMAC_ROCKCHIP`. `ARC_EMAC_CORE` is tristate, depends on `ARC || ARCH_ROCKCHIP || COMPILE_TEST`, and selects `MII`, `PHYLIB`, and `CRC32`. `EMAC_ROCKCHIP` selects the core and depends on OF IRQ and regulator support plus Rockchip architecture or compile testing.

## Control Flow
Kconfig evaluation first exposes `NET_VENDOR_ARC`; when enabled, it exposes ARC-specific driver options. Selecting `EMAC_ROCKCHIP` automatically selects `ARC_EMAC_CORE`, which controls building the shared ARC EMAC object.

## Dependencies
The symbols depend on kernel configuration infrastructure and networking support. Rockchip support depends on OF IRQ and regulator frameworks. The core selects PHY and CRC dependencies required by `emac_main.c`.

## Integration Points
This file feeds the kernel build system. The Makefile uses `CONFIG_ARC_EMAC_CORE` and `CONFIG_EMAC_ROCKCHIP` to decide whether to build `arc_emac.o` and `emac_rockchip.o`.

## Risks
Incorrect dependencies can hide the driver on valid platforms or expose it without required PHY/OF/regulator support. Because `ARC_EMAC_CORE` is a silent symbol, users generally reach it through a glue driver such as `EMAC_ROCKCHIP`.

## Test/Build Signals
Signals include `make oldconfig` or menuconfig visibility, successful `COMPILE_TEST` builds, and object inclusion when `CONFIG_EMAC_ROCKCHIP=m/y` selects `CONFIG_ARC_EMAC_CORE`.

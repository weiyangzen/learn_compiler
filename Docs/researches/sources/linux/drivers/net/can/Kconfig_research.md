# Research: sources/linux/drivers/net/can/Kconfig

## Purpose
This file defines the top-level Kconfig menu for Linux CAN network device drivers. It gates virtual CAN devices, common netlink CAN support, hardware controller drivers, serial line-discipline drivers, and debug builds.

## Important APIs/data structures
The primary menu symbol is `CAN_DEV`, which depends on the PF_CAN core symbol `CAN`. `CAN_NETLINK` enables the common CAN device framework features used by hardware drivers. Helper symbols include `CAN_CALC_BITTIMING` and hidden `CAN_RX_OFFLOAD`.

Hardware and virtual symbols in this file include `CAN_VCAN`, `CAN_VXCAN`, `CAN_AT91`, `CAN_BXCAN`, `CAN_CAN327`, `CAN_DUMMY`, `CAN_FLEXCAN`, `CAN_GRCAN`, `CAN_JANZ_ICAN3`, `CAN_KVASER_PCIEFD`, `CAN_SLCAN`, `CAN_SUN4I`, `CAN_TI_HECC`, and `CAN_XILINXCAN`.

## Control flow
Kconfig evaluation starts with `CAN_DEV`. If enabled, virtual drivers and `CAN_NETLINK` become visible. Most hardware controller options are placed inside `if CAN_NETLINK`, ensuring they build only with the common CAN netdevice framework. The file then sources submenus for controller families such as `c_can`, `cc770`, CTU CAN FD, M_CAN, SJA1000, SPI, USB, and other subdirectories.

## Dependencies
Individual drivers declare architecture, bus, and infrastructure dependencies such as `HAS_IOMEM`, `TTY`, `PCI`, `COMMON_CLK`, `MFD_JANZ_CMODIO`, and SoC architecture symbols. Several hardware drivers select `CAN_RX_OFFLOAD`; some select `NET_DEVLINK` or require DMA support.

## Integration points
The symbols are consumed by `drivers/net/can/Makefile` and subdirectory Makefiles to choose objects and directories. They also control compilation of driver-specific optional paths, such as debug messages through `CAN_DEBUG_DEVICES` and common timing calculation through `CAN_CALC_BITTIMING`.

## Risks
Misdeclared dependencies can expose drivers on platforms where required APIs or resources are unavailable, especially for `COMPILE_TEST` paths. Moving a driver outside `CAN_NETLINK` would break assumptions about common CAN netdevice helpers. Hidden selections such as `CAN_RX_OFFLOAD` must remain aligned with driver source usage.

## Test/build signals
Build signals include `allyesconfig`, `allmodconfig`, relevant architecture defconfigs, and `COMPILE_TEST` builds. Kconfig UI checks should confirm that platform, PCI, TTY, and virtual drivers appear only under their intended dependencies and that selected modules match the Makefile outputs.

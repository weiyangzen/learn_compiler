# Research: sources/linux/drivers/net/can/rockchip/Makefile

## Purpose
Defines how kbuild assembles the Rockchip CAN FD driver from its split implementation files.

## Important APIs/Data Structures
- `obj-$(CONFIG_CAN_ROCKCHIP_CANFD) += rockchip_canfd.o` links the composite object when enabled.
- `rockchip_canfd-objs` groups `rockchip_canfd-core.o`, `rockchip_canfd-ethtool.o`, `rockchip_canfd-rx.o`, `rockchip_canfd-timestamp.o`, and `rockchip_canfd-tx.o`.

## Control Flow
There is no runtime flow. At build time, kbuild compiles the five listed translation units and links them into one driver module or built-in object named `rockchip_canfd`.

## Dependencies
Driven by the Kconfig symbol `CONFIG_CAN_ROCKCHIP_CANFD`. The object list depends on shared declarations from `rockchip_canfd.h`.

## Integration Points
This file is the composition layer that combines probe/open/error handling, ethtool statistics, receive handling, timestamp conversion, and transmit handling into one platform driver binary.

## Risks
All listed objects are unconditional once the driver is enabled. Missing a new helper object here would surface as unresolved symbols; stale object names would fail the driver build.

## Test/Build Signals
A successful build should produce all five intermediate objects and link them into `rockchip_canfd.o`. Module builds should emit `rockchip_canfd.ko` with the platform-driver entry from the core object.

# Research: sources/linux/net/can/Kconfig

## Purpose
This file defines the PF_CAN network-layer core and protocol options. It enables the CAN bus subsystem and gates raw CAN, Broadcast Manager, CAN gateway/router, J1939, and ISO-TP protocol support.

## Important APIs/data structures
The top-level menu symbol is `CAN`, which selects `SKB_EXTENSIONS`. Protocol symbols include `CAN_RAW`, `CAN_BCM`, `CAN_GW`, and `CAN_ISOTP`; the file also sources `net/can/j1939/Kconfig`. Help text documents the socket-facing protocol families such as `AF_CAN` with `CAN_RAW` and `CAN_BCM`.

## Control flow
When `CAN` is disabled, all protocol options in this file are hidden. When enabled, raw, BCM, gateway, J1939, and ISO-TP choices become available. Several protocol modules default to enabled under the CAN subsystem, while ISO-TP is optional without a default.

## Dependencies
The file depends on generic networking and socket buffer extension infrastructure through the selected `SKB_EXTENSIONS`. J1939 dependencies are delegated to the sourced Kconfig file.

## Integration points
The symbols are consumed by `net/can/Makefile` to build `can.o`, `can-raw.o`, `can-bcm.o`, `can-gw.o`, the `j1939/` subdirectory, and `can-isotp.o`. These protocol modules provide socket and netlink interfaces used by CAN applications and routing tools.

## Risks
Changing defaults affects common CAN deployments because raw, BCM, and gateway support are currently default-enabled when CAN is selected. Removing `SKB_EXTENSIONS` selection would break protocols that rely on skb extension data. Incorrect source paths for J1939 would hide an entire protocol family.

## Test/build signals
Build signals include configs with `CAN=y`, `CAN=m`, individual protocol modules, and `CAN=n`. Kconfig UI should show protocol options only under CAN. Runtime smoke signals include loading selected protocol modules and opening AF_CAN sockets for raw, BCM, gateway, and ISO-TP where enabled.

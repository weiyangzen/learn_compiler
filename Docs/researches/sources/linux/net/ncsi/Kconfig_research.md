# Research: sources/linux/net/ncsi/Kconfig

## Purpose

This file declares kernel configuration options for NC-SI support. It gates compilation of the NC-SI subsystem and two optional OEM command flows used by the management code.

## Important APIs and Data Structures

The primary symbol is `CONFIG_NET_NCSI`, a boolean option that depends on `INET` and enables Network Controller Sideband Interface support. Two subordinate boolean options depend on `NET_NCSI`: `CONFIG_NCSI_OEM_CMD_GET_MAC` enables retrieval of MAC addresses from NC-SI firmware, and `CONFIG_NCSI_OEM_CMD_KEEP_PHY` enables a vendor flow intended to keep the PHY link up and avoid channel resets during host load.

There are no C data structures in this file, but the symbols materially change compiled control flow in the NC-SI management code.

## Control Flow

Kconfig evaluation first requires `INET`; if `NET_NCSI` is selected, the Makefile can include NC-SI objects. The OEM options become visible only when NC-SI is enabled. `ncsi-manage.c` checks these symbols through `IS_ENABLED()` to decide whether to run get-MAC-address, generic `GMCMA`, vendor OEM GMA, or Intel keep-PHY probe/configuration states.

## Dependencies

The only explicit dependency is `INET` for `NET_NCSI`, then `NET_NCSI` for the OEM options. The help text assumes an Ethernet driver explicitly supports NC-SI and calls the public NC-SI registration/start/stop APIs.

## Integration Points

`CONFIG_NET_NCSI` is consumed by `net/ncsi/Makefile`. `CONFIG_NCSI_OEM_CMD_GET_MAC` and `CONFIG_NCSI_OEM_CMD_KEEP_PHY` integrate with `ncsi-manage.c` state transitions and with OEM packet definitions and handlers in `internal.h`, `ncsi-cmd.c`, and `ncsi-rsp.c`.

## Risks

These are broad boolean switches with no platform/vendor constraints in Kconfig. Enabling the OEM options compiles flows that are guarded at runtime by manufacturer IDs and NC-SI version checks, but incorrect firmware behavior can still affect link setup or MAC assignment. The help text also implies driver cooperation; enabling `NET_NCSI` alone does not make a non-NCSI Ethernet driver work.

## Test and Build Signals

Build signals include successful allmodconfig/defconfig coverage with `NET_NCSI=y`, and additional builds with each OEM option on and off to cover `IS_ENABLED()` branches. Runtime signals include an NC-SI-capable driver registering a device, successful package/channel probing, and correct behavior when OEM get-MAC or keep-PHY options are enabled on supported and unsupported hardware.

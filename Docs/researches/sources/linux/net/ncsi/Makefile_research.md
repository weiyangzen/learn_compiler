# Research: sources/linux/net/ncsi/Makefile

## Purpose

This Makefile connects the NC-SI source files to the kernel build when `CONFIG_NET_NCSI` is enabled.

## Important APIs and Data Structures

The sole build rule is `obj-$(CONFIG_NET_NCSI) += ncsi-cmd.o ncsi-rsp.o ncsi-aen.o ncsi-manage.o ncsi-netlink.o`. There are no runtime APIs or data structures here, but the object list defines the compiled NC-SI subsystem boundary for this directory.

## Control Flow

When Kconfig resolves `CONFIG_NET_NCSI=y`, kbuild compiles and links command construction, response handling, asynchronous event handling, management state machine, and generic netlink support. When the option is disabled, none of these directory objects are built.

## Dependencies

The Makefile depends on the Kconfig symbol from `sources/linux/net/ncsi/Kconfig`. The listed objects depend on common headers in this directory, public NC-SI headers, netdevice APIs, skbuff APIs, generic netlink, and packet protocol registration.

## Integration Points

The object list reflects the architecture of the subsystem: `ncsi-manage.o` provides exported device lifecycle and VLAN APIs; `ncsi-cmd.o` serializes commands; `ncsi-rsp.o` parses responses and dispatches AENs; `ncsi-aen.o` handles asynchronous link/config events; `ncsi-netlink.o` exposes user-space control and raw command functionality.

## Risks

Any missing object in this list would cause link failures or silently remove functionality. Because `ncsi-netlink.o` is always built with `NET_NCSI`, generic netlink registration is part of baseline NC-SI rather than a separate option. Build breakage in any listed source blocks the entire NC-SI feature.

## Test and Build Signals

The principal signal is successful compilation with `CONFIG_NET_NCSI=y`. Link-time signals should confirm exported symbols from `ncsi-manage.o` resolve for Ethernet drivers and cross-object references such as `ncsi_xmit_cmd()`, `ncsi_rcv_rsp()`, `ncsi_aen_handler()`, and netlink response helpers resolve inside the NC-SI object set.

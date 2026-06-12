# Research: sources/linux/net/dcb/Kconfig

## Purpose
This Kconfig file exposes the `CONFIG_DCB` boolean option for Data Center Bridging support. It controls whether the kernel builds rtnetlink-based configuration support for DCB-capable Ethernet adapters.

## Important APIs/Data Structures
The main symbol is `config DCB`, a boolean prompt named "Data Center Bridging support" with default `n`. The help text defines the feature scope around Enhanced Transmission Selection, Priority-based Flow Control, DCB-capable NICs, and DCB-capable switches.

## Control Flow
Kconfig evaluation presents the option to users or defconfig authors. When enabled, the networking build can include the DCB netlink/event objects selected by the surrounding Makefile and parent networking configuration.

## Dependencies
This file declares no explicit `depends on` or `select` constraints. It relies on the parent networking Kconfig hierarchy to place DCB in a meaningful networking build context.

## Integration Points
`CONFIG_DCB` gates the DCB subsystem that provides rtnetlink commands implemented by `dcbnl.c` and event notification helpers implemented by `dcbevent.c`. Drivers with `struct dcbnl_rtnl_ops` depend on this support to expose DCB configuration to userspace tools.

## Risks
Because the option defaults to disabled, DCB-capable drivers or deployments need an explicit config choice. The lack of local dependency constraints means dependency correctness is inherited from parent menus and object-level build rules.

## Test/Build Signals
Configuration tests should verify that `CONFIG_DCB=y` builds the DCB objects and exposes RTM_GETDCB/RTM_SETDCB support, while `CONFIG_DCB=n` excludes the subsystem and leaves DCB driver hooks unavailable unless guarded elsewhere.

# Research: sources/linux/net/atm/Kconfig

## Purpose
`net/atm/Kconfig` exposes Asynchronous Transfer Mode protocol support and RFC2684 bridging options.

## Important APIs and Data Structures
The file defines `ATM` as a tristate protocol family, `ATM_BR2684` as a tristate RFC1483/2684 bridged-protocol module, and `ATM_BR2684_IPFILTER` as an optional per-VC IP filter feature.

## Control Flow
When `ATM` is enabled, the core ATM protocol object is built through `net/atm/Makefile`. `ATM_BR2684` depends on both `ATM` and `INET`, and builds the `br2684` netdevice-over-ATM backend. `ATM_BR2684_IPFILTER` depends on `ATM_BR2684` and compiles extra filtering code inside `br2684.c`.

## Dependencies
The Kconfig dependencies are `ATM`, `INET`, and the parent `NET` menu that sources this file. ATM card drivers and userspace tools are outside this file but are required for useful runtime operation.

## Integration Points
`ATM` drives core files such as address management, PVC/SVC/common handling, sysfs, and resources. `ATM_BR2684` registers an ATM ioctl backend and netdevices for bridged or routed payloads.

## Risks
The IP filter option is explicitly marked experimental. Selecting RFC2684 without suitable userspace setup and ATM hardware/driver support produces buildable code but no functional data path.

## Test and Build Signals
Build signals include successful `CONFIG_ATM=y/m` builds and `CONFIG_ATM_BR2684=y/m` builds with `CONFIG_INET`. Runtime validation includes ATM device registration, BR2684 backend ioctls, and optional filter ioctl behavior when `ATM_BR2684_IPFILTER` is enabled.

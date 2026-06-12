# Research: sources/linux/net/l2tp/Kconfig

## Purpose

`Kconfig` defines the build-time configuration surface for Linux L2TP support. It gates the L2TP core, optional debugfs diagnostics, L2TPv3 support, L2TP-over-IP sockets, and L2TP ethernet pseudowires.

## Important APIs and Data Structures

- `menuconfig L2TP` is the root tristate option. It depends on `INET` and selects `NET_UDP_TUNNEL`.
- `CONFIG_L2TP_DEBUGFS` enables the `l2tp_debugfs` module when both L2TP and debugfs are available.
- `CONFIG_L2TP_V3` enables L2TPv3 protocol support as a boolean under the L2TP core.
- `CONFIG_L2TP_IP` enables the L2TPv3 plain IP encapsulation socket support as a tristate depending on L2TPv3.
- `CONFIG_L2TP_ETH` enables ethernet pseudowire support as a tristate depending on L2TPv3.

## Control Flow

The root L2TP choice controls whether the core can be built in, built as a module, or omitted. Optional features then layer on top: debugfs requires both the core and `DEBUG_FS`; L2TPv3 must be selected before IP encapsulation or ethernet pseudowires are offered. The help text clarifies that the kernel handles only L2TP data packets while userspace is responsible for tunnel/session control protocol setup.

## Dependencies

The direct dependency chain is `INET` for the core, `DEBUG_FS` for diagnostics, and `L2TP_V3` for L2TPv3-specific encapsulation and pseudowire drivers. The root option selects `NET_UDP_TUNNEL`, matching the core driver's use of UDP encapsulation helpers.

## Integration Points

These symbols are consumed by `sources/linux/net/l2tp/Makefile` to build `l2tp_core.o`, `l2tp_debugfs.o`, `l2tp_ip.o`, `l2tp_netlink.o`, and `l2tp_eth.o`. They also affect conditional compilation in the C files, especially debugfs hooks, IPv6-adjacent module composition through the Makefile, and L2TPv3-only plain IP and ethernet support.

## Risks

The hierarchy must keep feature combinations valid. Enabling `L2TP_IP` or `L2TP_ETH` without `L2TP_V3` would expose code paths that depend on L2TPv3 headers and session semantics, so those options correctly depend on `L2TP_V3`. The root option's tristate nature must stay aligned with Makefile substitutions, or built-in/module combinations can silently omit required objects.

## Test and Build Signals

Build signals include all valid combinations of `CONFIG_L2TP=y/m`, `CONFIG_L2TP_DEBUGFS=y/m`, `CONFIG_L2TP_V3=y`, `CONFIG_L2TP_IP=y/m`, `CONFIG_L2TP_ETH=y/m`, and disabled states. Expected artifacts are the modules named in the help text: `l2tp_debugfs`, `l2tp_ip`, and `l2tp_eth`, plus core/netlink objects selected through the Makefile.

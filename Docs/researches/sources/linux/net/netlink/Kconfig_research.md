# Research: sources/linux/net/netlink/Kconfig

## Purpose
`netlink/Kconfig` defines the configuration option for the netlink diagnostic monitoring interface.

## Important APIs/Data Structures
- `config NETLINK_DIAG` is a tristate option labeled `NETLINK: socket monitoring interface`.
- The option defaults to `n`.
- Help text states it supports the monitoring interface used by the `ss` tool.

## Control Flow
This is build-configuration metadata, not executable control flow. When enabled, it allows the Makefile to include netlink diagnostic objects.

## Dependencies
The file relies on the kernel Kconfig system. The selected option is consumed by `sources/linux/net/netlink/Makefile` through `CONFIG_NETLINK_DIAG`.

## Integration Points
The netlink Makefile builds `netlink_diag.o` when this option is enabled. User-space tooling such as `ss` can use the resulting kernel interface to monitor netlink sockets.

## Risks
As a tristate option, diagnostic support may be built in, built as a module, or omitted. Users expecting `ss` netlink monitoring need the option enabled.

## Test/Build Signals
Build signals are presence or absence of `netlink_diag.o`/module output depending on `CONFIG_NETLINK_DIAG`. Kconfig UI should show the option with default disabled.

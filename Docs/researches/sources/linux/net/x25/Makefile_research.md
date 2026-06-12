# Research: sources/linux/net/x25/Makefile

## Purpose

`Makefile` defines how the X.25 packet layer is linked from its protocol, routing, device, timer, proc, forwarding, and optional sysctl source files.

## Important APIs/Data Structures

- `obj-$(CONFIG_X25) += x25.o` selects the aggregate object.
- `x25-y` lists the mandatory implementation files.
- `x25-$(CONFIG_SYSCTL) += sysctl_net_x25.o` adds sysctl support only when sysctl is enabled.

## Control Flow

Kbuild combines the listed objects into `x25.o`. The aggregate object contains `module_init(x25_init)` and `module_exit(x25_exit)` from `af_x25.c`, so link inclusion controls the protocol module lifecycle.

## Dependencies

The file depends on `CONFIG_X25` and `CONFIG_SYSCTL`. It also assumes that all mandatory X.25 helpers provide symbols referenced by `af_x25.c` and each other.

## Integration Points

The built object registers the socket family, packet type, netdevice notifier, procfs views, forwarding tables, route tables, timers, and optional sysctl table. Omitting `sysctl_net_x25.o` removes runtime sysctl registration while keeping protocol defaults from `af_x25.c`.

## Risks

Missing an object from `x25-y` would surface as unresolved symbols or missing runtime features. The optional sysctl object must stay guarded because `af_x25.c` calls `x25_register_sysctl()` only through declarations that are expected to match configuration.

## Test/Build Signals

Build signals include successful `CONFIG_X25=y/m` links and `CONFIG_SYSCTL=n` builds that omit `sysctl_net_x25.o`. Module builds should load/unload cleanly through the init/exit paths.

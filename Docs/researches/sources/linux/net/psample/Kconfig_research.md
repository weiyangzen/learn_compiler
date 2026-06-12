# Research: sources/linux/net/psample/Kconfig

## Purpose

`Kconfig` defines `PSAMPLE`, the configuration symbol for the packet-sampling generic netlink channel.

## Important APIs and Data Structures

The file contains `menuconfig PSAMPLE`, a tristate option named "Packet-sampling netlink channel", defaulting to `n`. Its help text describes a netlink channel for transferring sampled packets and metadata to userspace and notes the module name `psample`.

## Control Flow

There is no runtime flow. At configuration time, enabling `PSAMPLE` causes the Makefile to build `psample.o`; disabling it removes the generic netlink family and exported packet sampling APIs from the build.

## Dependencies

No explicit Kconfig dependencies are declared here. The implementation depends on generic netlink, skbuffs, network namespaces, and optional tunnel metadata support when `CONFIG_INET` is enabled.

## Integration Points

The symbol is consumed by `sources/linux/net/psample/Makefile`. Other networking components can depend on or select this symbol when they need to publish sampled packets through the psample API.

## Risks

Because this is a tristate library-like netlink facility, callers must handle it being absent unless they depend on it. Module builds must export the group and sample APIs cleanly. The default-off setting means regressions may be missed in broad default builds.

## Test and Build Signals

Build coverage should include `PSAMPLE=n`, `m`, and `y`, with `CONFIG_INET` both enabled and disabled for tunnel metadata sections. Runtime validation should confirm module load/unload and generic netlink family registration when enabled.

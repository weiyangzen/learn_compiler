# Research: sources/linux/net/6lowpan/Kconfig

## Purpose

`Kconfig` defines the 6LoWPAN feature switches for the networking stack. It selects the core 6LoWPAN support, optional debugfs support, RFC6282 next-header compression modules, and RFC7400 generic header compression modules.

## Important APIs/Data Structures

- `menuconfig 6LOWPAN`: tristate core support, dependent on `IPV6`.
- `config 6LOWPAN_DEBUGFS`: optional debugfs support, dependent on `6LOWPAN` and `DEBUG_FS`.
- `menuconfig 6LOWPAN_NHC`: tristate next-header/generic-header compression umbrella, default `y`.
- RFC6282 NHC configs: destination options, fragment, hop-by-hop, IPv6, mobility, routing, and UDP.
- RFC7400 GHC configs: hop-by-hop, UDP, ICMPv6, destination options, fragmentation options, and routing options.

## Control Flow

There is no runtime control flow. The file controls which objects the build system can include. The `if 6LOWPAN_NHC` block gates all NHC/GHC suboptions behind the common compression support switch.

## Dependencies

The core dependency is `IPV6`. Debugfs depends on `DEBUG_FS`. The individual compression options depend structurally on the enclosing `6LOWPAN_NHC` menu.

## Integration Points

`Makefile` consumes these symbols to build `6lowpan.o`, optional `debugfs.o`, and the separate `nhc_*`/`nhc_ghc_*` modules. `core.c` requests several NHC modules by name at module initialization.

## Risks

Because `6LOWPAN_NHC` defaults to enabled, most RFC6282 NHC modules also default to enabled; minimal builds must deliberately turn them off. GHC options do not default to enabled in this file, so RFC7400 compression coverage depends on explicit config. Debugfs writes can manipulate IPHC context at runtime, so enabling `6LOWPAN_DEBUGFS` expands the operational surface.

## Test/Build Signals

Build matrix signals include `CONFIG_6LOWPAN=m/y`, `CONFIG_6LOWPAN_DEBUGFS=y/n`, `CONFIG_6LOWPAN_NHC=m/y/n`, and individual NHC/GHC module combinations. Kconfig should reject 6LoWPAN without IPv6 and debugfs support without `DEBUG_FS`.

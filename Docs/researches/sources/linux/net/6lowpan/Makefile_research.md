# Research: sources/linux/net/6lowpan/Makefile

## Purpose

`Makefile` maps the 6LoWPAN Kconfig symbols to built objects. It assembles the core `6lowpan` module and conditionally builds next-header and generic-header compression modules.

## Important APIs/Data Structures

- `obj-$(CONFIG_6LOWPAN) += 6lowpan.o`: builds the core composite object.
- `6lowpan-y := core.o iphc.o nhc.o ndisc.o`: core module members.
- `6lowpan-$(CONFIG_6LOWPAN_DEBUGFS) += debugfs.o`: optional debugfs member.
- RFC6282 object rules: `nhc_dest.o`, `nhc_fragment.o`, `nhc_hop.o`, `nhc_ipv6.o`, `nhc_mobility.o`, `nhc_routing.o`, and `nhc_udp.o`.
- RFC7400 object rules: `nhc_ghc_ext_hop.o`, `nhc_ghc_udp.o`, `nhc_ghc_icmpv6.o`, `nhc_ghc_ext_dest.o`, `nhc_ghc_ext_frag.o`, and `nhc_ghc_ext_route.o`.

## Control Flow

There is no runtime control flow. Kbuild expands the `obj-*` and `6lowpan-*` variables according to the active configuration, either linking objects into built-in code or modules depending on tristate values.

## Dependencies

This file depends on symbols declared in `Kconfig`. It assumes the referenced object files exist in the same directory and that `core.o`, `iphc.o`, `nhc.o`, and `ndisc.o` together provide the core 6LoWPAN module.

## Integration Points

The core module generated here exports `lowpan_register_netdevice()`, `lowpan_header_compress()`, and `lowpan_header_decompress()` for lower-layer drivers. The separately built NHC/GHC objects provide compression handlers requested by `core.c` and called by `iphc.c`.

## Risks

Module naming is part of runtime integration: `core.c` calls `request_module_nowait("nhc_udp")` and similar names, so object/module naming changes would break autoloading. Conditional inclusion of `debugfs.o` must stay consistent with the stubs in `6lowpan_i.h`.

## Test/Build Signals

Successful builds under core-only, debugfs-enabled, NHC-disabled, and individual NHC/GHC module configurations are the main signals. Module autoload tests should verify requested `nhc_*` names still resolve.

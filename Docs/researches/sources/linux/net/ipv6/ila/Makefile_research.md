# Research: sources/linux/net/ipv6/ila/Makefile

## Purpose
This Makefile defines how the IPv6 Identifier Locator Addressing (ILA) module is built. It creates one composite `ila.o` object when `CONFIG_IPV6_ILA` is enabled.

## Important APIs/data structures
The important build variables are `obj-$(CONFIG_IPV6_ILA)` and `ila-objs`. The composite object includes `ila_main.o`, `ila_common.o`, `ila_lwt.o`, and `ila_xlat.o`.

## Control flow
Kbuild evaluates `CONFIG_IPV6_ILA`; when enabled, it links the listed object files into `ila.o` and includes that object in the directory build. When disabled, none of these ILA objects are selected from this Makefile.

## Dependencies
This Makefile depends on Kbuild composite-object semantics and on a source/object named `ila_xlat.o` outside this work item's source list. The listed C files also depend on IPv6, generic netlink, lightweight tunnels, and ILA UAPI definitions.

## Integration points
The build product is the module/core object that exposes ILA generic-netlink commands, per-net state, locator update helpers, and lightweight tunnel encapsulation support.

## Risks
If any object listed in `ila-objs` is missing or fails to compile, the composite ILA build fails. Because `ila_xlat.o` is part of the composite but not part of this research subset, behavior from xlat mapping commands cannot be fully assessed here.

## Test/build signals
The key build signal is enabling `CONFIG_IPV6_ILA` and confirming `ila.o` links from all four objects. Runtime smoke signals are successful module init, generic-netlink family registration, lwtunnel encap registration, and per-net xlat initialization.

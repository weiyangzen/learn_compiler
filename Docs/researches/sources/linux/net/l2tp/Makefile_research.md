# Research: sources/linux/net/l2tp/Makefile

## Purpose

`Makefile` maps L2TP Kconfig symbols to kernel objects. It ensures the L2TP core builds with local include paths and that optional protocol, netlink, pseudowire, PPP, debugfs, and IPv6 encapsulation pieces are included only for supported configurations.

## Important APIs and Data Structures

- `obj-$(CONFIG_L2TP) += l2tp_core.o` builds the core when L2TP is enabled.
- `CFLAGS_l2tp_core.o += -I$(src)` lets the core include local headers such as `l2tp_core.h` and `trace.h`.
- `obj-$(subst y,$(CONFIG_L2TP),$(CONFIG_*))` lines align optional objects with the root L2TP tristate.
- Optional objects are `l2tp_ppp.o`, `l2tp_ip.o`, `l2tp_netlink.o`, `l2tp_eth.o`, `l2tp_debugfs.o`, and conditionally `l2tp_ip6.o`.

## Control Flow

Kbuild evaluates the root core first. For optional modules, `$(subst y,$(CONFIG_L2TP),$(CONFIG_OPTION))` causes a `y` optional symbol to follow the root `CONFIG_L2TP` value, so a modular core causes related pieces to build as modules instead of built-ins. IPv6 plain IP encapsulation is added only when `CONFIG_IPV6` is non-empty and `CONFIG_L2TP_IP` is enabled under the root L2TP mode.

## Dependencies

The Makefile depends on Kconfig symbols `CONFIG_L2TP`, `CONFIG_PPPOL2TP`, `CONFIG_L2TP_IP`, `CONFIG_L2TP_V3`, `CONFIG_L2TP_ETH`, `CONFIG_L2TP_DEBUGFS`, and `CONFIG_IPV6`. It depends on Kbuild's `obj-*`, per-object `CFLAGS_*`, and `subst` expansion semantics.

## Integration Points

This file is the build integration for the L2TP C files in the same directory. `l2tp_core.o` exports symbols used by the optional modules. `l2tp_netlink.o` is tied to `CONFIG_L2TP_V3`, providing the generic netlink management plane used by L2TPv3 pseudowires such as `l2tp_eth.o`.

## Risks

The `subst` pattern is subtle: changing it can break built-in versus module consistency between the core and dependent objects. `l2tp_ip6.o` is gated by both IPv6 and `CONFIG_L2TP_IP`; if IPv6 handling moves into a separate Kconfig symbol, this condition would need revisiting. Optional objects depend on exported core symbols, so mismatched build modes can lead to unresolved symbols or missing module autoload aliases.

## Test and Build Signals

Build signals include verifying object inclusion with `CONFIG_L2TP=y`, `CONFIG_L2TP=m`, optional features enabled as built-ins or modules, and IPv6 disabled. Expected results are consistent module/built-in linkage and successful compilation of `l2tp_core.o` with the local include path.

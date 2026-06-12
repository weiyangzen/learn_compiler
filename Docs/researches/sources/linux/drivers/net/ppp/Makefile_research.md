# Research: sources/linux/drivers/net/ppp/Makefile

## Purpose
This Makefile maps PPP-related Kconfig symbols to the object files that implement the generic PPP core, TTY channels, compression/encryption backends, and PPP-over transport drivers.

## Important APIs/Data Structures
- `obj-$(CONFIG_PPP) += ppp_generic.o` builds the generic PPP character device, netdev, channel, and compressor registry.
- `obj-$(CONFIG_PPP_ASYNC) += ppp_async.o` and `obj-$(CONFIG_PPP_SYNC_TTY) += ppp_synctty.o` build TTY line-discipline channels.
- `obj-$(CONFIG_PPP_BSDCOMP)`, `obj-$(CONFIG_PPP_DEFLATE)`, and `obj-$(CONFIG_PPP_MPPE)` select the listed CCP compressor modules.
- PPP-over transport selections include PPPoE, PPPoL2TP, and PPTP object mappings.

## Control Flow
There is no runtime control flow. Kbuild evaluates the `obj-$(CONFIG_...)` assignments and includes objects as built-in objects or modules according to each symbol's value.

## Dependencies
- The dependency semantics come from `Kconfig`; this file assumes symbols are valid and only lists the object mapping.
- `pppox.o` is shared by PPPoE, PPPoL2TP, and PPTP selections.

## Integration Points
- The objects listed here provide module aliases and exported symbols used across the PPP subsystem. For example, channel modules call exported symbols from `ppp_generic.o`, and compressor modules register with the compressor registry in `ppp_generic.o`.
- This file sits at the build boundary between PPP configuration and concrete source files.

## Risks
- Multiple transport configs can request `pppox.o`; Kbuild handles duplicate object inclusion, but maintainers should keep shared-object expectations in mind.
- Adding a new Kconfig symbol without a corresponding object mapping here will silently omit the implementation from builds.

## Test/Build Signals
- Build verification is mostly configuration-based: each enabled PPP symbol should produce the matching object or module.
- Combined builds with `PPPOE`, `PPPOL2TP`, and `PPTP` should confirm shared `pppox.o` handling.

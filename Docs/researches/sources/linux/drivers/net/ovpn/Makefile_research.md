# Research: sources/linux/drivers/net/ovpn/Makefile

## Purpose
This Makefile defines how the kernel builds the OpenVPN data channel offload module when `CONFIG_OVPN` is enabled.

## Important APIs/Data Structures
The build target is `obj-$(CONFIG_OVPN) := ovpn.o`. The composite object `ovpn-y` includes bind, crypto, AEAD crypto, main netdevice registration, IO, generic netlink, generated netlink policy, peer, packet ID, socket, stats, TCP, and UDP source files.

## Control Flow
Kbuild compiles the listed objects and links them into `ovpn.o` only when the configuration symbol selects it. The Makefile itself has no runtime control flow.

## Dependencies
It depends on Kbuild composite-object rules and the `CONFIG_OVPN` Kconfig symbol. The listed sources bring in the runtime dependencies for netdevice, generic netlink, crypto, peer management, TCP, and UDP support.

## Integration Points
This is the build integration point for the entire `drivers/net/ovpn/` module. Adding or removing implementation files must be reflected here for them to become part of the module.

## Risks
Missing a source file from `ovpn-y` can compile headers but leave symbols unresolved at link time. Ordering generally does not encode runtime order, but generated netlink and implementation files must both be included.

## Test/Build Signals
Build with `CONFIG_OVPN=m` and `CONFIG_OVPN=y` to verify module and built-in linkage. Link errors for peer, netlink, socket, stats, TCP, UDP, or crypto symbols indicate Makefile coverage issues.

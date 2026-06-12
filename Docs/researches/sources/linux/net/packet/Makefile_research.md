# Research: sources/linux/net/packet/Makefile

## Purpose
`Makefile` maps packet socket Kconfig symbols to the objects built for the `net/packet` subsystem. It selects the core PF_PACKET implementation and the optional diagnostic module.

## Important APIs/Data Structures
- `obj-$(CONFIG_PACKET) += af_packet.o` builds the core packet socket object when `CONFIG_PACKET` is enabled.
- `obj-$(CONFIG_PACKET_DIAG) += af_packet_diag.o` builds the diagnostic object when `CONFIG_PACKET_DIAG` is enabled.
- `af_packet_diag-y += diag.o` composes `af_packet_diag.o` from `diag.o`.

## Control Flow
The kernel build system expands `obj-*` assignments based on Kconfig. If `CONFIG_PACKET` is built-in or module, `af_packet.o` follows that mode. If `CONFIG_PACKET_DIAG` is enabled, `diag.o` is linked into the `af_packet_diag` built-in object or module.

## Dependencies
This file depends on `sources/linux/net/packet/Kconfig` symbols. It names source objects in the packet directory but does not include or compile OVS code directly.

## Integration Points
The Makefile is the build bridge from Kconfig to packet socket implementation files. Packet socket availability affects tooling that observes packets on netdevices, including OVS-created or OVS-attached devices.

## Risks
Object names must stay aligned with actual source files and module naming expected by Kconfig help. If `CONFIG_PACKET_DIAG` is enabled without its composed `diag.o`, diagnostic builds fail. Changes here can alter module names or built-in composition.

## Test/Build Signals
Build with `CONFIG_PACKET=y`, `CONFIG_PACKET=m`, `CONFIG_PACKET_DIAG=y`, and `CONFIG_PACKET_DIAG=m` to verify object selection and module generation. Runtime validation is indirect: PF_PACKET sockets should work when `af_packet` is present, and packet socket diagnostics should work when `af_packet_diag` is present.

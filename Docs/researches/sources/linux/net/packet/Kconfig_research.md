# Research: sources/linux/net/packet/Kconfig

## Purpose
`Kconfig` defines build-time configuration options for Linux packet sockets and their diagnostic interface. It controls whether PF_PACKET support and packet socket monitoring support are built into the kernel or as modules.

## Important APIs/Data Structures
- `config PACKET` is a tristate option named "Packet socket". It enables the Packet protocol used by applications that communicate directly with network devices, such as tcpdump. As a module, it builds `af_packet`.
- `config PACKET_DIAG` is a tristate option named "Packet: sockets monitoring interface". It depends on `PACKET`, defaults to `n`, and enables PF_PACKET socket monitoring for tools such as `ss`.

## Control Flow
Kconfig evaluation exposes `PACKET` to the user and only exposes/enables `PACKET_DIAG` when `PACKET` is selected. The resulting symbols drive object selection in `net/packet/Makefile`.

## Dependencies
`PACKET_DIAG` has an explicit dependency on `PACKET`. The help text references userspace consumers such as tcpdump and ss but does not depend on any files outside the packet subsystem for configuration.

## Integration Points
`sources/linux/net/packet/Makefile` consumes `CONFIG_PACKET` and `CONFIG_PACKET_DIAG` to compile `af_packet.o` and `af_packet_diag.o`. Packet sockets also influence traffic observation around networking devices, including OVS ports, because tools like tcpdump use this facility.

## Risks
Disabling `PACKET` removes PF_PACKET support and can break packet capture and raw device communication tools. Enabling `PACKET_DIAG` without `PACKET` is prevented by Kconfig. The help text says "If unsure, say Y" for both options even though `PACKET_DIAG` defaults to `n`, so distribution policy must choose intentionally.

## Test/Build Signals
Build signals are `CONFIG_PACKET=y/m` producing built-in/module `af_packet` and `CONFIG_PACKET_DIAG=y/m` producing the diagnostic object. Runtime signals include tcpdump or other PF_PACKET users opening packet sockets, and `ss` being able to inspect packet sockets when diagnostics are enabled.

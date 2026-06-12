# Research: sources/linux/include/net/ipconfig.h

## Purpose
This header declares early automatic IP layer configuration state used during boot, especially BOOTP/DHCP/RARP-derived addresses and NFS root server information.

## Important APIs and Data Structures
- Extern globals include `ic_proto_enabled`, `ic_set_manually`, `ic_myaddr`, `ic_gateway`, `ic_servaddr`, `root_server_addr`, and `root_server_path`.
- Protocol flags are `IC_PROTO`, `IC_BOOTP`, `IC_RARP`, and `IC_USE_DHCP`.

## Control Flow
Boot-time IP configuration code sets global protocol flags and address variables based on command-line/manual settings or network discovery. Later boot consumers read these globals to configure networking and locate an NFS root server.

## Dependencies
The header depends on `linux/types.h` for fixed-width and big-endian address types. Definitions are declarations only and require storage in the IP configuration implementation.

## Integration Points
It integrates early network autoconfiguration with root filesystem mounting and boot server discovery. It is relevant to kernel init paths rather than normal runtime route management.

## Risks
The globals are marked by comment as initdata, so consumers must not assume long-term runtime availability after initialization cleanup. Protocol flags combine discovery choice and DHCP-over-BOOTP semantics, so bit masking must be precise.

## Test and Build Signals
Build with IP autoconfiguration support and NFS root scenarios. Runtime signals include manual IP command-line parsing, BOOTP/DHCP selection, RARP fallback, gateway assignment, and root server path/address propagation.

# Research: sources/linux/net/netfilter/ipvs/Kconfig

## Purpose
This Kconfig file defines the build-time configuration surface for IP Virtual Server support. It gates the core IPVS feature, protocol handlers, scheduler modules, helper modules, connection tracking integration, and scheduler table-size options.

## Important APIs/Data Structures
The top-level `menuconfig IP_VS` is a tristate depending on `INET`, `NETFILTER`, and compatible `NF_CONNTRACK`. Major booleans/tristates include `IP_VS_IPV6`, `IP_VS_DEBUG`, protocol flags for TCP/UDP/ESP/AH/SCTP, scheduler flags such as `IP_VS_RR`, `IP_VS_WRR`, `IP_VS_LC`, `IP_VS_MH`, `IP_VS_TWOS`, helper flags such as `IP_VS_FTP`, and `IP_VS_NFCT`/`IP_VS_PE_SIP`. Numeric knobs include `IP_VS_TAB_BITS`, `IP_VS_SH_TAB_BITS`, and `IP_VS_MH_TAB_INDEX`.

## Control Flow
The file first enables the IPVS menu, then conditionally exposes IPv6/debug/core connection-table sizing. It groups protocol load-balancing support, scheduler choices, scheduler-specific sizing, and application helpers. Dependencies and selects pull in defragmentation, CRC32C, conntrack/NAT, FTP conntrack, and IPVS NFCT support as needed.

## Dependencies
Dependencies are Kconfig symbols from networking, netfilter, conntrack, NAT, IPv6, SCTP CRC support, and protocol-specific conntrack helpers.

## Integration Points
The selected symbols drive `ipvs/Makefile` object inclusion and conditional compilation in IPVS source files. `IP_VS_TAB_BITS` becomes the default connection hash size used by `ip_vs_conn.c`, while scheduler/helper symbols select separate modules.

## Risks
Dependency mismatches can expose helpers without required netfilter features or omit protocol support expected by schedulers/helpers. Table-size ranges differ between 32-bit and 64-bit builds; bad defaults can create memory/performance tradeoffs.

## Test/Build Signals
Useful signals are `oldconfig`/`menuconfig` dependency resolution, allmodconfig/allnoconfig builds, module builds for each scheduler/helper, and boot/module-load checks for built-in versus modular IPVS configurations.

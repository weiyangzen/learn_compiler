# Research: sources/linux/include/uapi/linux/smc.h

## Purpose
`smc.h` defines generic netlink ABIs for Shared Memory Communications configuration and diagnostics, including PNET table management, SMC-R/SMC-D device information, link groups, user EIDs, and statistics.

## Important APIs/Data Structures
The header defines generic netlink family names `SMC_PNETID` and `SMC_GEN_NETLINK`, family versions, string length limits for PCI IDs, hostnames, and EIDs, plus many enums for commands and attributes. Attribute groups cover PNET entries, SMC-R devices/ports/links, SMC-D devices, link groups, connections, fallback reasons, system information, feature sets, user EIDs, and statistics. `SMC_LIMIT_HS` defines a handshake constraint flag.

## Control Flow
Userspace discovers the generic netlink families, sends commands to add/delete/flush/dump PNET entries or query SMC resources, and receives attribute-rich responses. The kernel validates attributes, updates SMC configuration state, and dumps live SMC-R/SMC-D topology and counters.

## Dependencies
The header is self-contained in includes but depends on generic netlink encoding and the SMC protocol implementation.

## Integration Points
Integration points include `smc-tools`, network configuration systems, RDMA or ISM-backed SMC devices, diagnostics, and kernel SMC connection management.

## Risks
The many nested attributes require strict length and type validation. Device identifiers and EIDs have fixed maximum lengths; truncation or missing termination can confuse userspace. Attribute numbering must remain stable for tooling compatibility.

## Test/Build Signals
Signals include generic netlink family discovery, PNET add/delete/dump tests, SMC-R/SMC-D diagnostic dumps, invalid attribute rejection, statistics consistency tests, and `smc-tools` build compatibility.


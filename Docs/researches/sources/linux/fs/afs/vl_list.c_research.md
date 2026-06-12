# Research: sources/linux/fs/afs/vl_list.c

## Purpose
`vl_list.c` manages Volume Location server objects and parses DNS resolver server-list payloads into AFS VL server lists with address lists, priority, weight, source, and status metadata.

## Important APIs/Data Structures
- `afs_alloc_vlserver()` and `afs_put_vlserver()` allocate/free individual `afs_vlserver` records.
- `afs_alloc_vlserver_list()` and `afs_put_vlserverlist()` manage flexible `afs_vlserver_list` arrays.
- `afs_extract_vlserver_list()` parses a DNS server-list payload into an ordered list.
- Internal helpers `afs_extract_le16()` and `afs_extract_vl_addrs()` decode little-endian fields and IPv4/IPv6 address records.

## Control Flow
Parsing validates the DNS payload type/version, allocates a target list, snapshots the previous list, then walks each encoded server entry. It normalizes unspecified protocol to UDP, defaults port 0 to `AFS_VL_PORT`, reuses matching previous server records when possible, parses address records, updates server address RCU pointers when new addresses exist, and insertion-sorts entries by lower priority then higher weight. Parse errors free partial state and dump the DNS payload unless allocation failed.

## Dependencies
The file depends on DNS resolver payload structures/constants, address-list allocation/merge helpers, RCU, VL server locks/refcounts, cell `vl_servers_lock`, and RxRPC peer-address construction through address-list merging.

## Integration Points
Cell DNS lookup code feeds resolver payloads into `afs_extract_vlserver_list()` and installs the returned list on `cell->vl_servers`. `proc.c` displays the resulting VL server/source/status data. VL probing and VL rotation consume the list and per-server address pointers.

## Risks
Payload parsing is bounds-sensitive; malformed DNS records must not overrun buffers. Reusing previous server records requires correct refcounting and address replacement. Empty address lists are allowed only if an existing server still has addresses. Sorting order affects VL server preference and failover behavior.

## Test/Build Signals
Runtime tests should parse valid IPv4, IPv6, mixed, empty-address, and weighted-priority DNS payloads; reject unsupported protocols and malformed lengths; reuse previous server records; and display expected data through procfs. Build signals include compatibility with DNS resolver structs and flexible-array allocation helpers.

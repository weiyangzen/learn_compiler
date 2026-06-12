# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_common_util.h

## Purpose
This header provides a shared utility for deriving an RDMA GID from a MAC address and IPv4 address.

## Important APIs/Data Structures
The only API is `usnic_mac_ip_to_gid(const char *mac, __be32 inaddr, char *raw_gid)`. It creates a link-local-style 16-byte GID with `fe80`, embeds the IPv4 address, and derives the interface identifier from the Ethernet MAC with `addrconf_addr_eui48`.

## Control Flow
The inline function writes fixed bytes, zeroes part of the prefix, copies the IPv4 address, then delegates EUI-48 conversion for the tail.

## Dependencies
It depends on `<net/addrconf.h>` for `addrconf_addr_eui48` and on standard memory helpers available to kernel code.

## Integration Points
`usnic_ib_main.c` uses it to derive the RDMA node GUID during device add. `usnic_ib_verbs.c` uses it in device and GID queries. Netdev and inet notifications update the underlying MAC/IP values that feed this helper.

## Risks
The helper assumes callers pass a 16-byte output buffer and valid MAC storage. Endianness of the embedded IPv4 address matters because callers pass `__be32` from netdev/IP state.

## Test/Build Signals
Build signal is inline compilation in main and verbs paths. Runtime signals include stable `query_gid` results and GID change events after MAC or IPv4 address updates.

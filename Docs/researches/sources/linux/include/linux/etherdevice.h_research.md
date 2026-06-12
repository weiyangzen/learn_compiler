# Research: sources/linux/include/linux/etherdevice.h

## Purpose
Provides Ethernet net_device allocation, address discovery, header handling, GRO hooks, MAC-address helpers, and skb packet-type helpers.

## Important APIs/Data Structures
APIs include platform/NVMEM/fwnode MAC retrieval, `eth_get_headlen()`, `eth_type_trans()`, Ethernet header operations, MAC address prepare/commit/validate helpers, `alloc_etherdev_mqs()`, devm allocation variants, and GRO helpers. Inline helpers classify, generate, copy, compare, increment, decrement, mask-match, and convert Ethernet addresses. Constants define reserved, IPv4 multicast, and IPv6 multicast base addresses.

## Control Flow
Drivers allocate Ethernet netdevs, obtain or set MAC addresses, validate address changes, and use header ops for skb transmit/receive handling. Receive paths classify destination MACs into broadcast, multicast, otherhost, or local packet types.

## Dependencies
Includes Ethernet UAPI, netdevice, random, CRC32, unaligned access, and bits-per-long headers.

## Integration Points
Used by nearly all Ethernet drivers and network core paths handling L2 headers, address lists, multicast filters, and skb classification.

## Risks
Many helpers assume at least 16-bit alignment or use optimized unaligned accesses conditionally. Broadcast is also multicast. `ether_addr_equal_64bits()` requires padded arrays. Random addresses must set local and clear multicast bits.

## Test/Build Signals
Signals include net driver builds, MAC validation tests, skb receive classification, multicast address matching, unaligned-access architecture builds, and Ethernet GRO/header regression tests.

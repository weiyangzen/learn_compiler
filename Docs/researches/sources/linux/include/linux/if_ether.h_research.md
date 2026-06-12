# Research: sources/linux/include/linux/if_ether.h

## Purpose
This header provides kernel Ethernet helpers around the Ethernet UAPI definitions. It standardizes access to Ethernet headers in SKBs and exposes helpers for address parsing/formatting.

## Important APIs/Data Structures
`MAC_ADDR_STR_LEN` describes the printable `XX:XX:XX:XX:XX:XX` length. `eth_hdr()` returns the MAC-header Ethernet header, `skb_eth_hdr()` returns the transmit-path header at `skb->data`, and `inner_eth_hdr()` returns an encapsulated Ethernet header from the inner MAC offset. Declarations include `eth_header_parse()` and `sysfs_format_mac()`.

## Control Flow
The inline helpers are direct pointer casts using SKB header offsets. Callers are responsible for ensuring that the SKB header pointers are valid for the path in use.

## Dependencies
It includes `linux/skbuff.h` for SKB access and `uapi/linux/if_ether.h` for `struct ethhdr`, address lengths, and protocol constants.

## Integration Points
Ethernet drivers, VLAN/tunnel code, bridge/macvlan paths, sysfs device address reporting, and generic networking header parsers rely on these helpers.

## Risks
Using `eth_hdr()` before setting the MAC header, or using `skb_eth_hdr()` when data does not point at the L2 header, produces invalid parsing. Formatting buffers must have enough space for the string representation.

## Test/Build Signals
Build coverage is broad across networking. Runtime signals include packet header parsing, sysfs MAC address output, tunnel inner header parsing, and sanitizer reports for malformed SKBs.

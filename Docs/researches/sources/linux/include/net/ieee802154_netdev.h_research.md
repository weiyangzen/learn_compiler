# Research: sources/linux/include/net/ieee802154_netdev.h

## Purpose
Defines the IEEE 802.15.4 netdevice interface: MAC header layouts, address conversion helpers, skb control block, MAC parameter structures, link-layer security operations, and MLME callbacks.

## Important APIs/Data Structures
Wire structures include frame control, beacon, security header, MAC command payloads, association/disassociation payloads, and complete frame wrappers. `struct ieee802154_hdr` combines frame control, sequence, source/destination addresses, and security header. APIs push, pull, and peek headers and frame types. `struct ieee802154_mac_cb` overlays skb control data. `ieee802154_llsec_ops` and `ieee802154_mlme_ops` define security table and management callbacks.

## Control Flow
Transmit paths build `ieee802154_hdr` or MAC command frames and push them onto skbs. Receive and parse paths pull or peek headers, perform PAN ID decompression, and populate `ieee802154_hdr` or skb MAC control block. Address helpers convert between sockaddr and internal little-endian address forms. MLME callers invoke optional device operations for association, scanning, starting, and security table updates.

## Dependencies
Depends on AF IEEE802154 address definitions, netdevice/skbuff, IEEE802154 constants, and cfg802154 types.

## Integration Points
Used by 802.15.4 netdevices, WPAN management, socket address validation, header operations, and link-layer security configuration.

## Risks
Bitfield layouts are endian-sensitive. `ieee802154_hdr_length()` temporarily pulls and then pushes skb data, so callers need mutable skb head state. `mac_cb` uses `skb->cb`, so control block ownership must be coordinated. Sockaddr size checks must match address type.

## Test/Build Signals
Signals include header push/pull round trips, PAN ID compression/decompression, address conversion tests, MAC command parsing, llsec operation dispatch, MLME callback behavior, and builds across endian/config variants.

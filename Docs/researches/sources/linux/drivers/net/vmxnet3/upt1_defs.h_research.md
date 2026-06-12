# Research: sources/linux/drivers/net/vmxnet3/upt1_defs.h

## Purpose
Shared UPT version 1 definitions used by the vmxnet3 virtual NIC interface. The header describes device-facing queue statistics, RSS configuration limits and layout, interrupt moderation levels, RSS hash type/function values, and feature bits used in vmxnet3 shared configuration.

## Important APIs/Data Structures
`struct UPT1_TxStats` contains 64-bit transmit counters for TSO packets/bytes, unicast/multicast/broadcast packets and bytes, transmit errors, and discards. `struct UPT1_RxStats` mirrors receive accounting with LRO counters, pre-LRO unicast/multicast/broadcast counters, out-of-buffer events, and receive errors. Interrupt moderation constants define no moderation, highest moderation, and adaptive moderation values.

RSS definitions include hash type bits for IPv4, TCP/IPv4, IPv6, and TCP/IPv6, hash function values for none and Toeplitz, `UPT1_RSS_MAX_KEY_SIZE`, `UPT1_RSS_MAX_IND_TABLE_SIZE`, and `struct UPT1_RSSConf` with hash type/function fields, key and indirection sizes, a 40-byte key, and a 128-entry indirection table. Feature bits include RX checksum verification, RSS, VLAN stripping, LRO, and inner checksum offload for Geneve/VXLAN.

## Control Flow
This header has no executable control flow. Runtime control is through data exchange: the vmxnet3 driver fills or reads these structures in shared memory, while the virtual device reports stats and consumes feature/RSS configuration fields according to the defined constants.

## Dependencies
The header depends on kernel integer types such as `u8`, `u16`, and `u64`, and on endian conversion macros because feature constants are expressed with `cpu_to_le64()`. It is included by `vmxnet3_defs.h`, which embeds UPT stats in vmxnet3 queue descriptors and references RSS/feature definitions in the device shared memory ABI.

## Integration Points
`UPT1_TxStats` and `UPT1_RxStats` are embedded in vmxnet3 transmit and receive queue descriptors for device-reported queue statistics. `UPT1_RSSConf` is used by the vmxnet3 RSS shared configuration path. The UPT feature bits integrate with `Vmxnet3_MiscConf.uptFeatures` in the vmxnet3 device-read shared area.

## Risks
These structures are part of a device ABI, so changing field order, size, endian representation, or maximum RSS sizes would break compatibility with the vmxnet3 virtual device. The feature enum uses little-endian constants; consumers must avoid treating them as host-endian bit numbers. RSS table/key sizes are fixed maxima, so command paths must validate device and user-provided sizes before copying into the arrays.

## Test/Build Signals
Build signals are successful inclusion through vmxnet3 headers with all kernel integer and endian types available. Runtime signals include correct ethtool or driver stats sourced from UPT queue counters, successful RSS configuration using the 40-byte key and 128-entry indirection table limits, and feature negotiation reflected in vmxnet3 shared configuration without endian mismatches.

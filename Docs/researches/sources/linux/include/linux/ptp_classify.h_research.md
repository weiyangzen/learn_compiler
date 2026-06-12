# Research: sources/linux/include/linux/ptp_classify.h

## Purpose
Defines packet classification and header helpers for IEEE 1588 PTP event messages.

## Important APIs/Data Structures
Defines PTP class flags, message types, ports, offsets, and `struct ptp_header` with clock and port identity structures. APIs include `ptp_classify_raw()`, `ptp_parse_header()`, `ptp_get_msgtype()`, `ptp_header_update_correction()`, `ptp_msg_is_sync()`, and `ptp_classifier_init()`.

## Control Flow
When `CONFIG_NET_PTP_CLASSIFY` is enabled, packet classification parses L2/VLAN/IPv4/IPv6/UDP framing. `ptp_get_msgtype()` uses the v1 control field or v2 transport/message field. Correction updates rewrite the header and, for UDP transports, update the checksum and mark the skb checksum state dirty.

## Dependencies
Includes unaligned access, IP, ktime, skbuff, UDP, and checksum helpers.

## Integration Points
Network drivers and timestamping paths use this to detect PTP event packets and adjust correction fields for hardware timestamping.

## Risks
Header parsing depends on initialized skb MAC headers and sufficient packet length. Checksum updates must match transport type; disabled builds return no classification.

## Test/Build Signals
Build with `CONFIG_NET_PTP_CLASSIFY`; packet tests should cover IPv4, IPv6, L2, VLAN, v1/v2, sync, and correction checksum updates.

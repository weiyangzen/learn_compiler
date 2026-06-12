# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mei/net.c

## Purpose
This file implements packet filtering and packet copy paths between the host network stack and CSME for the MEI SAP out-of-band data channel. It decides which received Ethernet frames should be copied or consumed for CSME and mirrors transmitted DHCP packets to CSME.

## Important APIs/data structures
The public entry points are `iwl_mei_rx_filter()` and `iwl_mei_tx_copy_to_csme()`. Filtering uses `struct iwl_sap_oob_filters`, including Ethernet multicast filters, IPv4 ARP/ICMP policy, TCP/UDP flex filters, and ICMPv6 flags. Filter decisions use `rx_handler_result_t` to distinguish host pass-through from consumed frames.

## Control flow
RX processing begins with `iwl_mei_rx_filter()`, which calls `iwl_mei_rx_pass_to_csme()` on the original skb. L2 multicast filters may provide an authoritative decision first. Otherwise, protocol dispatch routes IPv4 to TCP/UDP/ICMP and ARP-specific handlers; IPv6 is currently a stub except ICMPv6 handling embedded in the IPv4 switch's protocol path is unreachable for real IPv6 packets. If CSME needs a frame, the skb is copied when the host must still receive it, the MAC header is restored, and `iwl_mei_add_data_to_ring()` queues it without direct MEI signaling from RX context. TX mirroring detects DHCP client-to-server UDP packets, converts the 802.11 header plus SNAP payload into an Ethernet-style payload, and queues a callback data packet.

## Dependencies
The file depends on Linux skb, Ethernet, ARP, IP, UDP, ICMP, ieee80211 header helpers, netdevice RX handler semantics, and SAP filter/header definitions from `sap.h`. It depends on `iwl_mei_add_data_to_ring()` implemented in `main.c`.

## Integration points
`main.c` installs the RX handler and invokes `iwl_mei_rx_filter()` under RCU when CSME filters are available. The iwlwifi TX path can call `iwl_mei_tx_copy_to_csme()` to report DHCP transmission events.

## Risks
Protocol parsing depends on `pskb_may_pull()` and correct skb header offsets; malformed or short packets must fall back safely. IPv6 filtering is largely unimplemented, so CSME IPv6 expectations may not be fully met. Consumed RX frames are freed by the caller, so return value discipline is important. DHCP TX conversion assumes enough copied packet structure to pull 802.11 header, IV, and SNAP bytes.

## Test/build signals
Useful signals include multicast filter matches, ARP request/reply forwarding decisions, TCP/UDP port filter behavior, DHCP callback data appearing in SAP rings, and RX handler return values preserving or consuming frames as expected. KASAN/skbuff validation and packet-injection tests would catch header-offset mistakes.

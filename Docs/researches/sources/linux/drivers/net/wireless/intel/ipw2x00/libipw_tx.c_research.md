# Research: sources/linux/drivers/net/wireless/intel/ipw2x00/libipw_tx.c

## Purpose
`libipw_tx.c` converts Ethernet sk_buffs into `libipw_txb` collections of 802.11 transmit fragments. It adds SNAP headers, handles QoS classification, fragmentation, optional RTS frame generation, host-side encryption, FCS reservation, and calls the driver-provided transmit callback.

## Important APIs/Data Structures
Exported APIs are `libipw_xmit()` and `libipw_txb_free()`. Important helpers are `libipw_copy_snap()`, `libipw_encrypt_fragment()`, `libipw_alloc_txb()`, and `libipw_classify()`. Key data structures are `struct libipw_txb`, `struct libipw_device`, `struct libipw_hdr_3addrqos`, and `struct libipw_crypt_data`.

## Control Flow
`libipw_xmit()` checks queue fullness, locks `ieee->lock`, verifies a transmit callback and minimum skb size, decides encryption while exempting EAPOL when 802.1X is enabled, extracts Ethernet addresses, builds ToDS or adhoc 802.11 headers, optionally adds QoS control and classifies IP ToS, strips the Ethernet header, optionally performs MSDU encryption such as TKIP MIC, calculates fragmentation size including crypto/FCS overhead, allocates a TXB, optionally prepends an RTS frame, fills each fragment with header, SNAP on the first fragment, payload bytes, MPDU encryption, and FCS space, then unlocks and calls `hard_start_xmit()`. On callback failure it frees the TXB; on allocation failure it stops the net queue and returns busy.

## Dependencies
This file depends on `libipw.h`, Ethernet/IP/TCP headers, sk_buff allocation/manipulation, crypto ops, spinlocks, netdevice stats, and driver callbacks for queue state, QoS state, and hardware transmit.

## Integration Points
Network stack transmit paths call `libipw_xmit()` through driver netdev ops. Crypto providers contribute MPDU/MSDU size overhead and hooks. The hardware driver owns `hard_start_xmit()` and consumes `struct libipw_txb`. `libipw_wx.c` and driver security callbacks determine `ieee->sec` and crypto slots used here.

## Risks
Fragment sizing must account for 802.11 header, SNAP, encryption prefix/postfix, MSDU postfix, and FCS; mistakes cause overruns or malformed frames. The code mutates and pulls the input skb while building fragments, so error paths need careful skb ownership. Only infra and adhoc address layouts are filled. QoS classification uses IP ToS mapping and assumes IP header access is valid after Ethernet parsing.

## Test/Build Signals
Runtime signals include successful data transmission in infrastructure and adhoc modes, correct EAPOL pass-through, WEP/TKIP/CCMP encrypted TX, fragmentation at configured thresholds, RTS inclusion when configured, queue stop/resume behavior on allocation pressure, and accurate TX stats.

# Research: sources/linux/net/batman-adv/fragmentation.c

## Purpose
Handles batman-adv unicast fragmentation and reassembly. It fragments oversized unicast payloads into up to 16 `BATADV_UNICAST_FRAG` packets, buffers incoming fragments by originator and sequence number, merges complete chains, purges stale fragment buffers, and forwards fragments without merging when the next hop cannot carry the reassembled packet.

## Important APIs/data structures
Exports `batadv_frag_purge_orig()`, `batadv_frag_skb_buffer()`, `batadv_frag_skb_fwd()`, and `batadv_frag_send_packet()`. Key data includes `struct batadv_frag_packet`, per-originator `struct batadv_frag_table_entry` buckets, `struct batadv_frag_list_entry`, fragment sequence numbers, fragment index `no`, total size, per-chain locks, and counters for TX/FWD bytes and packets.

## Control flow
Receive buffering linearizes a fragment, selects a bucket by sequence number, clears old chains, inserts the fragment in reverse order, validates total sizes and overflow, and moves a complete chain out of the table. Merge expands the first skb, strips the fragment header, restores Ethernet header positioning, copies remaining payloads, and rejects nested fragments. Forwarding looks up the final destination router and forwards the fragment as-is if reassembly would exceed the next-hop MTU. Sending computes a safe fragment size bounded by MTU and `BATADV_FRAG_MAX_FRAG_SIZE`, creates tail fragments by splitting the skb, then prepends a fragment header to the final piece.

## Dependencies
Uses hard-interface primary selection, originator/router lookup, unicast send helpers, skb linearization/splitting/head expansion APIs, jiffies, overflow checking, spinlocks, and batman-adv counters.

## Integration points
Receive paths call `batadv_frag_skb_buffer()` for incoming fragments and `batadv_frag_skb_fwd()` before attempting costly reassembly. Unicast send paths call `batadv_frag_send_packet()` when an skb exceeds the outgoing MTU. Originator cleanup calls `batadv_frag_purge_orig()`.

## Risks
Fragment reassembly is sensitive to memory pressure, skb linearization, size accounting, duplicate fragments, nested-fragment rejection, and sequence bucket reuse. The send path consumes or frees skb ownership on errors; callers must respect return contracts. MTU miscalculation can produce unforwardable fragments or unnecessary fragmentation.

## Test/build signals
Runtime counters `BATADV_CNT_FRAG_TX`, `BATADV_CNT_FRAG_TX_BYTES`, `BATADV_CNT_FRAG_FWD`, and `BATADV_CNT_FRAG_FWD_BYTES` indicate activity. Tests should cover complete/out-of-order chains, duplicate fragments, mismatched total size, oversized totals, timeout purge, nested-fragment rejection, and fragmentation with skb frag lists.

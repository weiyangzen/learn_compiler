# Research: sources/linux/drivers/net/wwan/mhi_wwan_mbim.c

## Purpose
Implements raw-IP MBIM networking over an MHI data channel. It registers WWAN netdev links, wraps outgoing IP packets into MBIM NTB/NDP16 headers, parses incoming MBIM NTBs, deaggregates datagrams by MBIM session, and maintains per-link statistics.

## Important APIs/Data Structures
Module entry is `module_mhi_driver(mhi_mbim_driver)`. `struct mhi_mbim_context` tracks the MHI device, aggregate RX fragments, MRU, RX queue size, NTB sequences, TX lock, delayed RX refill work, and per-session hash lists. `struct mhi_mbim_link` stores a netdev, session ID, RCU hash node, and 64-bit stats. `struct mbim_tx_hdr` is the compact TX NTB/NDP header. WWAN ops are `mhi_mbim_setup`, `mhi_mbim_newlink`, and `mhi_mbim_dellink`; netdev ops include open, stop, xmit, and stats.

## Control Flow
Probe allocates context, prepares MHI transfer, records RX queue size, and registers WWAN ops. `newlink` creates a session mapping, optionally offset by controller-specific mux ID. TX serializes on `tx_lock`, prepends one MBIM NDP carrying one IP datagram, queues the SKB to MHI, and stops the netdev queue if the MHI TX ring is full. DL callback handles MHI split packets with frag-list aggregation on `-EOVERFLOW`; a completed NTB is validated, iterated across NDPs and DPEs, copied into per-link SKBs, protocol-tagged as IPv4/IPv6, accounted, and delivered with `netif_rx`.

## Dependencies
Depends on MHI, WWAN core, netdevice APIs, CDC NCM/MBIM structures, USB header definitions, SKB frag lists, RCU, delayed work, and `u64_stats_sync`.

## Integration Points
Pairs with MHI controllers exposing `IP_HW0_MBIM`. User space creates WWAN links for MBIM sessions. Control-plane setup is expected out of band through QMI/MBIM control channels.

## Risks
The current source has a duplicate `struct mhi_mbim_link *link` declaration in `mhi_mbim_ndo_open`, which is a direct C build error. RX copies datagrams rather than sharing buffers; malformed offsets are partly guarded by `skb_copy_bits`, but DPE offset/length bounds rely on copy failures. Session lookup in `newlink` checks `if_id` while stored sessions include mux offset, which may allow unexpected collisions on special controllers. Fragment aggregation must free `skbagg_head` on remove to avoid leaks.

## Test/Build Signals
Build currently should fail on the duplicate local declaration unless patched. Functional tests should cover MBIM header generation, NTB/NDP validation, sequence wrap, MHI overflow fragment aggregation, multiple sessions, unknown protocol drops, stats consistency, queue-full wakeups, and remove while aggregate RX data is pending.

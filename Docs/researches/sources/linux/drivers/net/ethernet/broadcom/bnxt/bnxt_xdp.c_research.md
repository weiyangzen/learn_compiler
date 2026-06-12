# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_xdp.c

## Purpose
`bnxt_xdp.c` implements BNXT XDP support. It builds TX descriptors for XDP_TX and XDP_REDIRECT, handles XDP TX completions, initializes `xdp_buff` instances on RX, runs attached BPF programs, attaches/detaches XDP programs with ring reconfiguration, supports ndo XDP transmit, builds SKBs from fragmented XDP buffers, and exposes RX RSS hash metadata to XDP.

## Important APIs and Data Structures
- Public APIs are `bnxt_xmit_bd()`, `bnxt_tx_int_xdp()`, `bnxt_xdp_attached()`, `bnxt_xdp_buff_init()`, `bnxt_xdp_buff_frags_free()`, `bnxt_rx_xdp()`, `bnxt_xdp_xmit()`, `bnxt_xdp()`, `bnxt_xdp_build_skb()`, and `bnxt_xdp_rx_hash()`.
- `DEFINE_STATIC_KEY_FALSE(bnxt_xdp_locking_key)` controls whether external XDP transmit uses a per-ring spinlock.
- XDP TX completion state is stored in `struct bnxt_sw_tx_bd` fields such as `action`, `page`, `xdpf`, `rx_prod`, and frag metadata.
- `struct bnxt_xdp_buff` extends `struct xdp_buff` with RX completion pointers and completion type for RSS hash reporting.

## Control Flow
- RX path prepares an `xdp_buff` with `bnxt_xdp_buff_init()` and calls `bnxt_rx_xdp()`. If no program is attached, the packet continues to the stack.
- `bnxt_rx_xdp()` runs `bpf_prog_run_xdp()` and handles `XDP_PASS`, `XDP_TX`, `XDP_REDIRECT`, `XDP_DROP`, `XDP_ABORTED`, and invalid actions. TX and redirect consume the packet and arrange buffer recycling or replacement.
- `XDP_TX` uses the original RX page DMA mapping, syncs it for device, emits TX BDs with `__bnxt_xmit_xdp()`, reuses RX data, and later recycles pages on TX completion.
- `XDP_REDIRECT` allocates a replacement RX buffer, calls `xdp_do_redirect()`, and marks redirect event state; external redirect transmit uses `bnxt_xdp_xmit()`.
- `bnxt_tx_int_xdp()` walks completed XDP TX descriptors. Redirect completions unmap DMA and return frames; XDP_TX completions recycle pages/frags back to the RX page pool and may ring the RX doorbell.
- `bnxt_xdp_set()` validates MTU, HDS, shared-ring requirements, and ring availability, closes the NIC if running, swaps the BPF program, updates XDP feature flags and ring counts, recalculates ring parameters, then reopens the NIC.

## Dependencies
- Depends on Linux BPF/XDP APIs, page pool helpers, DMA mapping/sync APIs, netdev locking, BNXT ring/doorbell helpers, RX/TX descriptor macros, and completion formats from BNXT HSI.
- Assumes XDP is enabled in page mode and that XDP requires shared RX/TX rings in this driver.
- `bnxt_xdp_rx_hash()` depends on RX completion fields and BNXT RSS helper behavior to map hardware packet type into `enum xdp_rss_hash_type`.

## Integration Points
- Netdevice BPF setup calls `bnxt_xdp()` for `XDP_SETUP_PROG`.
- Netdevice XDP transmit path calls `bnxt_xdp_xmit()`.
- BNXT RX polling code calls `bnxt_xdp_buff_init()`, `bnxt_rx_xdp()`, and `bnxt_xdp_build_skb()` when needed.
- BNXT TX completion handling calls `bnxt_tx_int_xdp()` for the XDP TX ring.
- XDP metadata kfunc or callback users can call `bnxt_xdp_rx_hash()` through the driver's XDP context.

## Risks
- Buffer ownership is delicate across XDP actions: pages can be reused, recycled, returned to xdp core, or passed to the stack. Any missed branch can leak or double recycle pages.
- Fragmented XDP support depends on `xdp_buff_has_frags()`, shared info accounting, and `bnxt_xdp_buff_frags_free()` clearing `nr_frags`.
- XDP attach reconfigures ring counts and closes/reopens the NIC; errors can leave old/new program and feature state mismatched if future changes alter ordering.
- External `bnxt_xdp_xmit()` maps frames for DMA and only unmaps on completion; TX ring reset paths must handle outstanding XDP_REDIRECT descriptors.
- RSS hash reporting depends on completion type and flags; unsupported or missing completion data returns `-ENODATA` or reduced L2/L3/L4 type information.

## Test and Build Signals
- Build should cover XDP/BPF-enabled kernel configurations and descriptor type checking.
- Runtime tests should attach/detach XDP programs, exercise PASS/DROP/ABORTED/TX/REDIRECT, use fragmented and non-fragmented packets, test large MTU rejection without frag support, reject HDS/shared-ring incompatible modes, and run external `ndo_xdp_xmit`.
- Completion-path tests should verify DMA unmap for redirects, page-pool recycling for XDP_TX, RX doorbell updates, and RSS hash metadata for L2/L3/L4 flows.

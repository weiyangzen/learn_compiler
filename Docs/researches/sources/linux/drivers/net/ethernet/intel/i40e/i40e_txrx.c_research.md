# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_txrx.c

## Purpose

`i40e_txrx.c` is the main data-plane implementation for the Intel i40e Ethernet driver. It programs Flow Director filters, allocates and tears down Tx/Rx descriptor rings, cleans completed Tx and Rx work from NAPI, adapts interrupt throttling, builds received SKBs, runs XDP actions, and maps outbound SKBs/XDP frames into hardware descriptors.

## Important APIs/Data Structures

- Public entry points include `i40e_add_del_fdir()`, `i40e_clean_tx_ring()`, `i40e_free_tx_resources()`, `i40e_get_tx_pending()`, `i40e_detect_recover_hung()`, `i40e_force_wb()`, `i40e_clean_programming_status()`, `i40e_setup_tx_descriptors()`, `i40e_clean_rx_ring()`, `i40e_free_rx_resources()`, `i40e_setup_rx_descriptors()`, `i40e_release_rx_desc()`, `i40e_alloc_rx_buffers()`, `i40e_process_skb_fields()`, `i40e_is_non_eop()`, `i40e_xmit_xdp_tx_ring()`, `i40e_xdp_ring_update_tail()`, `i40e_update_rx_stats()`, `i40e_finalize_xdp_rx()`, `i40e_napi_poll()`, `__i40e_maybe_stop_tx()`, `__i40e_chk_linearize()`, `i40e_lan_select_queue()`, `i40e_lan_xmit_frame()`, and `i40e_xdp_xmit()`.
- The central objects are `struct i40e_ring`, `struct i40e_tx_buffer`, `struct i40e_rx_buffer`, `struct i40e_vsi`, `struct i40e_pf`, `struct i40e_q_vector`, `union i40e_rx_desc`, `struct i40e_tx_desc`, `struct i40e_tx_context_desc`, and `struct i40e_filter_program_desc`.
- Flow Director helpers synthesize dummy IPv4/IPv6 packets with TCP, UDP, SCTP, or raw IP payloads, then submit a filter programming descriptor plus a dummy data descriptor on the FDIR VSI Tx ring.
- Rx helpers manage reusable page-backed buffers, `xdp_buff` state for multi-buffer packets, RSS hash/checksum/VLAN metadata, PTP Rx timestamps, and conversion to either copied SKBs or SKBs built around the page buffer.
- Tx helpers prepare VLAN flags, TSO context descriptors, Tx timestamp context descriptors, checksum and tunnel offload fields, Flow Director ATR descriptors, DMA mappings, descriptor writeback cadence, and queue stop/wake accounting.

## Control Flow

- Sideband Flow Director insertion starts at `i40e_add_del_fdir()`, dispatches by ethtool flow type and protocol, allocates a dummy packet, fills headers and optional flexible payload bytes, programs an FDIR descriptor via `i40e_fdir()`, adds a dummy data descriptor, rings the FDIR Tx tail, and lets Tx cleanup free the raw packet.
- Programming-status Rx descriptors are detected with `i40e_rx_is_programming_status()`. `i40e_clean_programming_status()` dispatches FD status descriptors to `i40e_fd_handle_status()`, which tracks full-table and missing-entry errors and can auto-disable ATR or sideband programming when filter space is exhausted.
- Ring setup allocates software buffer arrays and coherent descriptor memory. Tx setup reserves space for head writeback; Rx setup records the current XDP program and allocates `rx_bi`. Cleanup walks outstanding DMA mappings and SKBs/XDP frames/pages, handles AF_XDP-specific cleanup when `xsk_pool` is present, zeroes descriptors, and resets producer/consumer indexes.
- NAPI polling first cleans all Tx rings in the vector, then distributes the Rx budget across Rx rings, using AF_XDP zero-copy cleaners when a ring has an XSK pool and normal `i40e_clean_rx_irq()` otherwise. It completes NAPI only when all rings report complete, then updates adaptive ITR and re-enables interrupts.
- `i40e_clean_rx_irq()` replenishes buffers in batches, reads descriptor writeback state after a DMA read barrier, handles programming-status descriptors, builds one `xdp_buff` across non-EOP descriptors, runs XDP, finalizes XDP Tx or redirect batches, builds an SKB for pass-to-stack packets, populates packet metadata, submits to GRO, recycles or frees pages, and updates Rx statistics.
- `i40e_lan_xmit_frame()` pads too-short frames and delegates to `i40e_xmit_frame_ring()`. The ring path counts descriptors, linearizes when hardware gather limits would be exceeded, stops the subqueue if space is low, prepares offloads/context descriptors, optionally inserts ATR, DMA maps the skb fragments in `i40e_tx_map()`, sets EOP/RS on the final descriptor, and writes the hardware tail when needed.
- XDP transmit uses `i40e_xmit_xdp_ring()` for both XDP_TX and ndo_xdp_xmit. It checks ring space, maps the frame and fragments, marks the final descriptor with `I40E_TXD_CMD`, records `next_to_watch`, and updates the tail through `i40e_xdp_ring_update_tail()`.

## Dependencies

- Includes Linux networking, BPF/XDP, prefetch, SCTP, MPLS, DMA mapping, NAPI, SKB, VLAN, checksum, IPv6 extension-header, PTP, and netdevice queue APIs.
- Depends on local contracts from `i40e_txrx_common.h` for `build_ctob()`, XDP result bits, status descriptor detection, stats updates, and XSK declarations.
- Depends on `i40e_type.h` for descriptor layouts, descriptor command/status masks, capability bits, and `I40E_DESC_UNUSED()`.
- Uses `i40e_trace.h` tracepoints and `i40e_xsk.h` AF_XDP zero-copy routines.
- Uses packet-type parsing through `libie_rx_pt_parse()` and `libeth_rx_pt_*()` helpers from Intel networking libraries.

## Integration Points

- Netdevice integration is through `ndo_start_xmit`-style `i40e_lan_xmit_frame()`, `ndo_select_queue`-style `i40e_lan_select_queue()`, and `ndo_xdp_xmit`-style `i40e_xdp_xmit()`.
- NAPI and interrupt integration flows through `i40e_napi_poll()`, adaptive ITR calculation, PF interrupt dynamic-control register writes, and software interrupt/writeback helpers.
- XDP integration uses per-Rx-ring `xdp_prog`, per-queue XDP Tx rings, redirect flushing, multi-buffer fragments, and AF_XDP zero-copy hooks.
- Flow Director integrates with ethtool ntuple sideband rules, ATR sampling on Tx TCP flows, PF filter counters, FD status descriptors returned on Rx rings, and debug logging under the FD debug mask.
- PTP integration stamps incoming packets with `i40e_ptp_rx_hwtstamp()` and reserves one outbound timestamp request via PF state bits and context descriptors.
- DCB integration appears in Tx queue selection and VLAN priority insertion when DCB is enabled.

## Risks

- Descriptor producer/consumer indexes, DMA barriers, and tail writes must remain precisely ordered; incorrect ordering can expose partially initialized descriptors or miss completions.
- Page reuse relies on page-count biasing, page offsets, CPU/device sync ranges, and architecture-dependent page sizes. Mistakes can corrupt received data or leak pages.
- XDP multi-buffer and SKB conversion paths share ring state through `next_to_clean`, `next_to_process`, and `xdp->data`; error paths must consume all fragments consistently.
- Tx DMA-map failure rollback is index-sensitive, especially after wraparound and context/ATR descriptors.
- Flow Director sideband packet buffers are freed later by Tx cleanup; any failure path that loses ownership can leak memory or double-free.
- Adaptive ITR and forced writeback paths directly program interrupt registers; regressions can produce interrupt storms, latency spikes, or stuck Tx completions.
- ATR and sideband Flow Director share finite hardware table space and intentionally auto-disable under pressure, so changes can alter user-visible ntuple behavior.

## Test/Build Signals

- Build coverage should at least compile the i40e driver with XDP, PTP, DCB, and AF_XDP-related configuration combinations enabled.
- Runtime signals include successful interface bring-up/down, Tx/Rx traffic, NAPI completion without stuck polling, no DMA mapping warnings, and stable queue stop/wake counters under load.
- Functional traffic checks should cover VLAN Tx/Rx, TSO, checksum offload, UDP/GRE/IPIP tunnel offloads, RSS hash delivery, PTP timestamp request paths, XDP_PASS/XDP_DROP/XDP_TX/XDP_REDIRECT, AF_XDP zero-copy rings, and jumbo or multi-buffer Rx.
- Flow Director tests should add/delete TCP, UDP, SCTP, IPv4, and IPv6 ntuple rules and verify programming-status behavior when the FD table fills.
- Useful diagnostics are ring stats (`tx_busy`, `tx_linearize`, `restart_queue`, Rx allocation failures, page reuse/busy/waive counters), `hw_csum_rx_error`, FD error counters, tracepoints, and queue hang recovery via forced writeback.

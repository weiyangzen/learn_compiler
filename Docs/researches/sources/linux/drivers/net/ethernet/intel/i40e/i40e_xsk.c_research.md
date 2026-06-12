# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_xsk.c

## Purpose
This file implements AF_XDP zero-copy support for the i40e driver. It associates XSK buffer pools with queue pairs, swaps RX software ring storage between normal and zero-copy formats, drives zero-copy RX through XDP, drives zero-copy TX from userspace descriptors, handles completion accounting, and implements the netdev XSK wakeup path.

## Important APIs/Data Structures
- Public functions include `i40e_xsk_pool_setup`, `i40e_realloc_rx_bi_zc`, `i40e_clear_rx_bi_zc`, `i40e_alloc_rx_buffers_zc`, `i40e_clean_rx_irq_zc`, `i40e_clean_xdp_tx_irq`, `i40e_xsk_wakeup`, `i40e_xsk_clean_rx_ring`, `i40e_xsk_clean_tx_ring`, and `i40e_xsk_any_rx_ring_enabled`.
- `struct i40e_ring` is the central runtime object. This file uses ring indices, descriptors, `rx_bi_zc`, `tx_bi`, `xsk_pool`, `xdp_prog`, XDP ring pointers, queue index, NAPI vector, and statistics fields.
- XSK/XDP objects include `struct xsk_buff_pool`, `struct xdp_buff`, `struct xdp_desc`, and `struct bpf_prog`.
- `PKTS_PER_BATCH` controls batched TX descriptor fill size.

## Control Flow
- Pool setup calls enable or disable helpers. Enable validates main VSI and queue bounds, DMA maps the XSK pool, sets the AF_XDP zero-copy queue bit, optionally disables the live queue pair, reallocates RX software buffers to `xdp_buff *`, re-enables the queue, and wakes RX. Disable reverses the process and unmaps DMA.
- RX refill uses `xsk_buff_alloc_batch`, writes DMA addresses into RX descriptors, clears the next descriptor status, and releases descriptors to hardware.
- RX cleaning reads completed descriptors under NAPI, handles programming-status descriptors, builds multi-fragment XDP buffers, runs the XDP program, handles `PASS`, `TX`, `REDIRECT`, `DROP`, `ABORTED`, and need-wakeup conditions, replenishes descriptors, finalizes XDP flushes, and updates RX stats.
- XDP pass constructs an skb by copying from the zero-copy buffer and any frags, processes normal skb fields, and submits it to GRO.
- TX cleaning reads the hardware head, accounts completed XSK frames and driver-originated XDP frames separately, returns XDP frames, reports completions with `xsk_tx_completed`, arms writeback, then transmits more zero-copy descriptors from the XSK TX queue.
- Wakeup validates PF/VSI state, XDP enablement, queue id, and pool presence, then either marks scheduled NAPI missed or forces a writeback interrupt.

## Dependencies
- Includes BPF trace support, unroll helpers, `net/xdp_sock_drv.h`, `i40e_txrx_common.h`, and `i40e_xsk.h`.
- Depends on i40e descriptor helpers, queue-pair enable/disable, XDP TX helpers, stats helpers, NAPI, DMA synchronization, and XSK pool APIs.

## Integration Points
- Used by the i40e RX/TX fast path when a queue has an AF_XDP pool and XDP is enabled.
- `i40e_xsk_wakeup` is wired to netdev AF_XDP wakeup operations.
- Queue setup integrates with live queue-pair reset logic so pool attach/detach can happen while the device is running.

## Risks
- Ring index wraparound and mixed XSK/XDP completion accounting are error-prone; off-by-one mistakes can leak buffers or corrupt descriptors.
- `i40e_xsk_pool_enable` sets the queue bit and maps DMA before live queue reconfiguration; later errors need careful cleanup by callers or subsequent disable paths.
- Zero-copy RX converts buffers to skbs by copying on `XDP_PASS`; allocation failures and frag handling must free XSK buffers exactly once.
- Need-wakeup state must reflect RX/TX starvation accurately or userspace sockets may stall.
- Descriptor size, DMA sync direction, and EOP handling must stay aligned with i40e hardware expectations.

## Test/Build Signals
- Builds with i40e when AF_XDP/XDP support is available in the kernel configuration.
- Runtime signals include successful AF_XDP zero-copy socket bind, queue attach/detach, XDP redirect/TX/drop/pass behavior, userspace TX completion, `need_wakeup` behavior, and no leaks or DMA warnings during queue shutdown.

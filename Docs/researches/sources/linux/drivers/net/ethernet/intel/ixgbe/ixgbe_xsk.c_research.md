# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_xsk.c

## Purpose
This file implements AF_XDP zero-copy support for the `ixgbe` PF driver. It connects XSK UMEM pools to Rx/XDP queues, allocates zero-copy Rx buffers, runs XDP programs on received XSK buffers, builds SKBs for `XDP_PASS`, drives zero-copy XSK Tx, and cleans zero-copy Rx/Tx resources.

## Important APIs/Data Structures
- `ixgbe_xsk_pool()` returns the XSK pool for a ring only when an XDP program is active and the queue is marked in `adapter->af_xdp_zc_qps`.
- `ixgbe_xsk_pool_setup()` dispatches pool enable/disable and is the bind/unbind entry point for AF_XDP setup.
- `ixgbe_alloc_rx_buffers_zc()` fills Rx descriptors with DMA addresses from `xsk_buff_alloc()`.
- `ixgbe_clean_rx_irq_zc()` is the zero-copy Rx NAPI cleaner. It handles descriptor completion, XDP actions, SKB construction, statistics, refill, and need-wakeup state.
- `ixgbe_clean_xdp_tx_irq()` and `ixgbe_xsk_clean_tx_ring()` clean XDP/XSK Tx completions and notify the XSK pool with `xsk_tx_completed()`.
- `ixgbe_xsk_wakeup()` validates queue state and re-arms queue interrupts to kick NAPI when userspace asks for progress.

## Control Flow
Pool setup validates queue IDs against real Rx/Tx queues, DMA maps the XSK pool, disables a running queue if necessary, sets or clears the AF_XDP zero-copy queue bit, re-enables the queue, and wakes Rx so descriptors start flowing.

Rx cleaning loops until the NAPI budget is reached or no descriptor has a length. It periodically refills descriptors, rejects non-EOP or discard-marked buffers, syncs the XSK buffer for CPU, then calls `ixgbe_run_xdp_zc()`. `XDP_REDIRECT` goes through `xdp_do_redirect()`, `XDP_TX` converts the buffer to an XDP frame and transmits on an XDP ring, `XDP_DROP` frees the buffer, and `XDP_PASS` copies metadata/data into an SKB and sends it into the normal receive path.

Tx zero-copy transmission peeks descriptors from the XSK pool, syncs DMA for device, writes advanced Tx descriptors, advances `next_to_use`, updates the tail, and releases consumed XSK descriptors. Tx completion walks hardware writebacks from `next_to_clean` to `next_to_use`, returns kernel XDP frames or counts XSK frames, updates statistics, completes XSK frames, sets need-wakeup when applicable, and then tries to transmit more.

## Dependencies
- Uses kernel AF_XDP/XDP APIs from `<net/xdp_sock_drv.h>`, `<net/xdp.h>`, and `<linux/bpf_trace.h>`.
- Depends on `ixgbe.h` and `ixgbe_txrx_common.h` for adapter/ring state, descriptor helpers, queue enable/disable, XDP transmit helpers, stats helpers, and interrupt rearm.
- Relies on shared ring fields such as `next_to_use`, `next_to_clean`, `xsk_pool`, `rx_buffer_info`, `tx_buffer_info`, `tail`, and `q_vector`.

## Integration Points
- AF_XDP bind/unbind paths call `ixgbe_xsk_pool_setup()`.
- The NAPI receive path selects `ixgbe_clean_rx_irq_zc()` for zero-copy rings.
- XDP Tx and AF_XDP Tx completion paths call `ixgbe_clean_xdp_tx_irq()`.
- The netdev XSK wakeup hook calls `ixgbe_xsk_wakeup()`.
- Queue teardown/reset calls `ixgbe_xsk_clean_rx_ring()` and `ixgbe_xsk_clean_tx_ring()` to return outstanding XSK resources.

## Risks
- Queue validation must keep Rx, Tx, XDP, and real netdev queue counts aligned; wrong queue mapping can DMA-map an XSK pool that the hardware path cannot service.
- Descriptor ownership relies on memory barriers and DMA sync calls. Missing ordering can expose stale buffer addresses or packet data on weakly ordered architectures.
- Need-wakeup state is sensitive to refill failure and ring-empty conditions; incorrect state can leave userspace spinning or sleeping indefinitely.
- `XDP_PASS` copies the zero-copy buffer into an SKB, so metadata lengths and packet size calculations must stay consistent with XDP buffer layout.
- Shared XDP Tx rings may require locking via `ixgbe_xdp_locking_key`; missing locking can corrupt producer indexes.

## Test/Build Signals
- Build requires AF_XDP/XDP-enabled kernel configuration and the `ixgbe` objects that provide the referenced queue and XDP helpers.
- Runtime validation should cover AF_XDP zero-copy bind/unbind, Rx `XDP_PASS`, `XDP_DROP`, `XDP_TX`, and `XDP_REDIRECT`, Tx-only wakeups, need-wakeup mode, queue reset while a pool is bound, and link-down behavior.
- Useful counters are per-ring packet/byte stats, XSK completed-frame notifications, Rx allocation failure counters, and absence of DMA mapping/unmapping warnings.

# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_xdp.c

## Purpose
This file implements igc XDP program attachment and AF_XDP zero-copy pool setup. It handles safe XDP program swaps, XDP redirect target feature updates, DMA mapping for XSK pools, and per-queue ring/NAPI quiescing when zero-copy state changes while XDP is active.

## Important APIs/Data Structures
- `igc_xdp_set_prog()` attaches or detaches `adapter->xdp_prog`.
- `igc_xdp_setup_pool()` dispatches to pool enable or disable based on whether the `struct xsk_buff_pool *pool` argument is non-NULL.
- `igc_xdp_enable_pool()` validates queue id and frame size, maps the pool for DMA, sets `IGC_RING_FLAG_AF_XDP_ZC` on paired RX/TX rings, and optionally wakes the queue.
- `igc_xdp_disable_pool()` unmaps the pool and clears the same ring flags.
- The implementation uses `adapter->num_rx_queues`, `adapter->num_tx_queues`, `adapter->rx_ring[]`, `adapter->tx_ring[]`, shared ring `q_vector->napi`, and `adapter->xdp_prog`.

## Control Flow
Program attach rejects jumbo MTUs above `ETH_DATA_LEN`. If the netdev is running and the boolean XDP-enabled state changes, each RX/TX queue pair is disabled and its NAPI context is disabled before the program pointer is swapped. The old BPF program is released after `xchg()`. XDP redirect target features are then set or cleared, and queues are re-enabled in reverse order.

Pool enable first validates queue bounds and ensures the XSK frame size can hold a full Ethernet frame plus double VLAN tags. It maps the pool with `xsk_pool_dma_map()`. If the device is running and XDP is enabled, it disables the specific RX/TX rings and NAPI before setting AF_XDP zero-copy flags, then reenables the queue and calls `igc_xsk_wakeup()` for RX. Pool disable mirrors the sequence, obtains the current pool through `xsk_get_pool_from_qid()`, unmaps DMA, clears flags, and reenables rings if needed.

## Dependencies
The file includes `<linux/if_vlan.h>`, `<net/xdp_sock_drv.h>`, `igc.h`, and `igc_xdp.h`. It depends on igc ring enable/disable helpers, NAPI APIs, BPF program reference counting, XDP feature helpers, XSK DMA mapping/unmapping, and `IGC_RX_DMA_ATTR`.

## Integration Points
Netdev XDP setup calls `igc_xdp_set_prog()`. AF_XDP bind/unbind paths call `igc_xdp_setup_pool()`. Ring configuration and fast paths inspect `IGC_RING_FLAG_AF_XDP_ZC` and `adapter->xdp_prog` to select XDP/zero-copy behavior. `igc_xsk_wakeup()` is used to restart queue activity after pool activation.

## Risks
XDP is intentionally rejected for jumbo frames, so MTU changes and XDP attach ordering must preserve that limitation. Pool enable maps DMA before ring flags are set; if wakeup fails after flags are set, the code unmaps the pool but does not explicitly clear the flags in that error path. Queue changes only quiesce rings when both the netdev is running and XDP is enabled, so callers must ensure non-XDP AF_XDP state transitions are safe. RX and TX rings are assumed to share the same NAPI context.

## Test/Build Signals
Compile signals include availability of XDP socket driver APIs and igc ring helpers. Runtime tests should include attaching and detaching an XDP program, rejecting XDP with jumbo MTU, binding and unbinding AF_XDP zero-copy pools per queue, exercising invalid queue ids and too-small frame sizes, and traffic after pool enable/disable while the interface is running.

# Research: sources/linux/drivers/net/ethernet/google/gve/gve_dqo.h

## Purpose

This header is the DQO datapath interface layer. It declares DQO TX, RX, XDP, XSK, ring allocation, ring lifecycle, completion cleanup, buffer posting, doorbell, and NAPI functions. It also provides inline helpers for DQO TX and IRQ doorbell writes and for encoding interrupt coalescing intervals.

## Important APIs and Data Structures

- DQO TX/RX entry points: `gve_tx_dqo`, `gve_features_check_dqo`, `gve_tx_poll_dqo`, `gve_rx_poll_dqo`, `gve_clean_tx_done_dqo`.
- XDP/XSK hooks: `gve_xdp_rx_timestamp`, `gve_xdp_poll_dqo`, `gve_xsk_tx_poll_dqo`, `gve_xdp_tx_flush_dqo`.
- Ring lifecycle functions: `gve_tx_alloc_rings_dqo`, `gve_tx_free_rings_dqo`, `gve_tx_start_ring_dqo`, `gve_tx_stop_ring_dqo`, `gve_rx_alloc_ring_dqo`, `gve_rx_alloc_rings_dqo`, `gve_rx_free_ring_dqo`, `gve_rx_free_rings_dqo`, `gve_rx_start_ring_dqo`, `gve_rx_stop_ring_dqo`.
- RX posting and doorbell functions: `gve_rx_post_buffers_dqo`, `gve_rx_write_doorbell_dqo`.
- Inline helpers: `gve_tx_put_doorbell_dqo`, `gve_setup_itr_interval_dqo`, `gve_write_irq_doorbell_dqo`, and `gve_set_itr_coalesce_usecs_dqo`.
- Constants: DQO ITR bits and interval mask, default TX/RX interrupt rate limits, max interval, reinjection completion timeout, and completion-tag deallocation timeout.

## Control Flow

The primary flow exposed here is selected by `gve_main.c` when the queue format is DQO. TX send paths call `gve_tx_dqo`; NAPI calls `gve_tx_poll_dqo`, `gve_xdp_poll_dqo`, `gve_xsk_tx_poll_dqo`, and `gve_rx_poll_dqo`; open/close and reconfiguration paths allocate/start/stop/free DQO rings. RX setup calls `gve_rx_post_buffers_dqo` and rings receive doorbells. Interrupt coalescing writes pass through `gve_setup_itr_interval_dqo`, which converts microseconds to the device's two-microsecond granularity and encodes the result with enable bits.

## Dependencies

The header includes `gve_adminq.h` and depends on structures declared in the driver's common headers, including `gve_priv`, `gve_notify_block`, queue resource structures, TX/RX allocation config structures, `net_device`, `sk_buff`, `xdp_md`, and NAPI. Doorbell helpers depend on `priv->db_bar2`, big-endian device-provided doorbell indices, and Linux `iowrite32`.

## Integration Points

`gve_main.c` uses this header to switch DQO behavior throughout probe, open, close, NAPI, XDP, queue management, and ethtool reconfiguration. `gve_ethtool.c` uses DQO coalescing constants and the ITR setter. `gve_rx_dqo.c` provides several declared RX functions. `gve_buffer_mgmt_dqo.c` supplies buffer allocation helpers called by DQO RX code. The DQO TX implementation is referenced through prototypes but is not part of this listed file group.

## Risks

Doorbell register writes rely on correctly interpreted device-provided indices; wrong endian handling or stale queue resources can write to the wrong BAR slot. ITR conversion truncates to two-microsecond units and masks to 12 bits; callers must validate bounds before setting coalescing. DQO NAPI behavior differs from GQI because DQO interrupts are automatically masked and re-enabled through DQO IRQ doorbells. Timeout constants for reinjection and completion-tag deallocation describe correctness-sensitive TX completion behavior outside this header.

## Test and Build Signals

Build success confirms the DQO prototypes match their implementations. Runtime signals include DQO queue creation, NAPI polling, TX/RX doorbell progress, ethtool coalescing updates, XDP metadata timestamp support, and reset/reconfiguration paths that call the DQO lifecycle hooks without unresolved symbols.

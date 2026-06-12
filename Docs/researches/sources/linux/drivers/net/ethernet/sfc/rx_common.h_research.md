# Research: sources/linux/drivers/net/ethernet/sfc/rx_common.h

## Purpose
This header declares common RX infrastructure shared by SFC RX datapath and hardware-specific queue code. It defines refill sizing constants, RX buffer access helpers, DMA sync helpers, queue lifecycle APIs, GRO delivery, RSS helpers, filter comparison helpers, optional RFS hooks, and filter table lifecycle functions.

## Important APIs/Data Structures
- `EFX_RX_PREFERRED_BATCH`, `EFX_RX_MAX_FRAGS`, and `EFX_RECYCLE_RING_SIZE_10G` define refill and scatter/recycle sizing.
- `efx_rx_buf_va()` converts an RX buffer page and offset to a CPU virtual address.
- `efx_rx_buf_hash()` extracts the packet hash from the RX prefix with aligned or bytewise access.
- Queue APIs include `efx_probe_rx_queue()`, `efx_init_rx_queue()`, `efx_fini_rx_queue()`, `efx_remove_rx_queue()`, and `efx_fast_push_rx_descriptors()`.
- Buffer APIs include `efx_recycle_rx_pages()`, `efx_discard_rx_packet()`, `efx_unmap_rx_buffer()`, `efx_sync_rx_buffer()`, and `efx_free_rx_buffers()`.
- Optional RFS declarations are compiled under `CONFIG_RFS_ACCEL`.

## Control Flow
The header has no standalone flow except inline helpers. `efx_sync_rx_buffer()` performs the DMA synchronization needed before CPU packet access. Other declarations are implemented in `rx_common.c` and are called by RX event and queue management code.

## Dependencies
It depends on `net_driver.h` definitions for `struct efx_nic`, `struct efx_channel`, `struct efx_rx_queue`, `struct efx_rx_buffer`, frame-size macros, and RX prefix offsets. It also depends on DMA APIs and optional RFS types.

## Integration Points
`rx.c` includes this header for packet delivery and buffer management. NIC-specific RX implementations use the queue lifecycle and descriptor refill APIs. Filter and RSS code use the helper declarations to compare specs and manage accelerated RFS.

## Risks
Constants must match the RX buffer geometry in `net_driver.h` and page split logic in `rx_common.c`. Hash extraction assumes `efx->rx_packet_hash_offset` points into a valid RX prefix. `efx_sync_rx_buffer()` assumes the buffer has a valid DMA mapping and length supplied by the caller.

## Test/Build Signals
Compilation should cover normal and `CONFIG_RFS_ACCEL` builds. Runtime signals include successful RX queue setup, descriptor refill, RX hash reporting, DMA sync before packet access, page recycling, GRO delivery, RSS context lookup, and RFS filter insertion/expiry when enabled.

# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_rx.c

## Purpose
Implements receive queue allocation, DMA page posting, output queue setup/teardown, RX packet polling, SKB construction, checksum metadata handling, and descriptor refill for the Octeon EP VF driver.

## Important APIs/Data Structures
- Public entry points: `octep_vf_setup_oqs()`, `octep_vf_oq_dbell_init()`, `octep_vf_free_oqs()`, and `octep_vf_oq_process_rx()`.
- Internal helpers: `octep_vf_setup_oq()`, `octep_vf_free_oq()`, `octep_vf_oq_fill_ring_buffers()`, `octep_vf_oq_refill()`, `octep_vf_oq_check_hw_for_pkts()`, and `__octep_vf_oq_process_rx()`.
- Uses `struct octep_vf_oq`, `struct octep_vf_oq_desc_hw`, `struct octep_vf_rx_buffer`, and response headers from `octep_vf_rx.h`.
- Uses the device hardware operations table through `oct->hw_ops.setup_oq_regs()`.

## Control Flow
Setup allocates an `octep_vf_oq`, coherent descriptor ring, receive buffer tracking array, and one page per descriptor. After index reset, chip-specific hardware operations bind queue MMIO registers. Doorbell initialization posts all descriptors as credits.

RX polling checks the hardware packet counter, accumulates `pkts_pending`, processes up to NAPI budget, unmaps pages, reads the response header, builds SKBs, handles multi-buffer packets with RX frags, sets checksum state from optional offload metadata, and submits packets with `napi_gro_receive()`. Once `refill_count` reaches threshold, new pages are mapped into used descriptors and credits are written back to hardware.

Teardown frees any posted pages, coherent descriptor memory, buffer metadata, and queue structures while decrementing `num_oqs`.

## Dependencies
Uses Linux PCI/device DMA APIs, `dev_alloc_page()`, `dma_map_page()`, `napi_build_skb()`, SKB helpers, NAPI GRO, memory barriers, MMIO `readl()`/`writel()`, and configuration macros from `octep_vf_config.h`.

## Integration Points
The file plugs into netdev/NAPI receive processing through `oq->napi` and `octep_vf_oq_process_rx()`. Hardware-specific register setup is delegated to `oct->hw_ops`. Firmware capabilities in `oct->fw_info.rx_ol_flags` determine whether extended RX metadata is parsed.

## Risks
- Allocation or DMA mapping failures reduce refill capacity and can starve RX if not recovered.
- Multi-buffer packet error paths must unmap and release all involved descriptor pages; mistakes cause leaks or DMA reuse hazards.
- The packet counter wrap/clear logic assumes unsigned counter semantics and infrequent register clearing.
- Checksum offload trust depends on firmware-populated flags matching packet data.

## Test/Build Signals
Build signal is successful compilation of the VF driver. Runtime signals include clean probe and queue setup, no DMA mapping errors, RX packets reaching the stack, expected GRO/checksum behavior, increasing per-OQ stats, and refill doorbell writes maintaining traffic under load.

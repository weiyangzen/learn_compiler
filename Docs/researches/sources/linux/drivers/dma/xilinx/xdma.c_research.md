# Research: sources/linux/drivers/dma/xilinx/xdma.c

## Purpose
This file implements the AMD/Xilinx PCIe XDMA engine as a DMAengine provider. It discovers H2C and C2H channels from hardware registers, allocates descriptor blocks from DMA pools, supports slave SG, cyclic, and interleaved DMA transactions, configures MSI-X style IRQ vector routing, and exposes optional user interrupt enable/disable/query helpers.

## Important APIs/data structures
- `struct xdma_chan`: per-channel `virt-dma` wrapper with direction, descriptor pool, cached `dma_slave_config`, IRQ number, busy flag, and completion used during synchronization/stop.
- `struct xdma_desc`: software descriptor with descriptor blocks, descriptor counts, cyclic/interleaved metadata, frame/period tracking, and an error flag.
- `struct xdma_device`: top-level platform instance containing regmap, H2C/C2H channel arrays, IRQ range metadata, and one aggregated `dma_device`.
- Preparation/startup helpers:
  - `xdma_alloc_desc()`, `xdma_fill_descs()`, `xdma_link_sg_desc_blocks()`, `xdma_link_cyclic_desc_blocks()`
  - `xdma_prep_device_sg()`, `xdma_prep_dma_cyclic()`, `xdma_prep_interleaved_dma()`
  - `xdma_xfer_start()` / `xdma_xfer_stop()`
- IRQ/public helpers: `xdma_channel_isr()`, `xdma_irq_init()`, `xdma_enable_user_irq()`, `xdma_disable_user_irq()`, and `xdma_get_user_irq()`.

## Control flow
Probe validates platform data, captures the IRQ resource range and register window, builds a regmap, detects available H2C and C2H channels by checking channel identifiers, initializes each channel with `vchan_init()`, sets DMAengine capability bits, registers the aggregated `dma_device`, and then programs/request IRQs. Client prep routines allocate one or more descriptor blocks from a DMA pool, fill them with little-endian hardware descriptors, and queue them through `virt-dma`. `xdma_issue_pending()` moves submitted descriptors to issued state and calls `xdma_xfer_start()` if the channel is idle. The ISR reads clear-on-read status, validates error bits, reads completed descriptor counts, and then handles three major cases: partial SG progress requiring restart, cyclic/interleaved period completion with repeat/load-EOT semantics, or final completion that removes the virtual descriptor and calls `vchan_cookie_complete()`. Synchronization stops hardware if needed, waits for the last interrupt if the engine still reports busy, and then delegates cleanup to `vchan_synchronize()`.

## Dependencies
- `virt-dma` for queue and callback handling.
- Regmap MMIO abstraction, DMA pools, platform data from `<linux/platform_data/amd_xdma.h>`, and exported API types from `<linux/dma/amd_xdma.h>`.
- Assumes a PCI parent device exists somewhere above the platform device so descriptor DMA pools can be allocated against a PCI DMA-capable device.

## Integration points
- Registers one `dma_device` exposing `DMA_SLAVE`, `DMA_CYCLIC`, `DMA_INTERLEAVE`, `DMA_REPEAT`, and `DMA_LOAD_EOT`.
- Uses `dma_device.filter` with `xdma_filter_fn()` and platform-provided `device_map`/`device_map_cnt`.
- Exports user interrupt control helpers for other kernel components using the same XDMA block.
- Build integration comes via `CONFIG_XILINX_XDMA` in the local Makefile.

## Risks
- `xdma_alloc_chan_resources()` walks up the parent chain until it finds a PCI device; non-PCI integration would fail at runtime.
- Residue reporting in `xdma_tx_status()` is implemented only for cyclic descriptors; non-cyclic SG/interleaved transfers mainly return cookie state.
- Interrupt completion logic for interleaved/repeat transactions is intricate, especially around `DMA_PREP_REPEAT` and `DMA_PREP_LOAD_EOT`; ordering bugs there could cause extra repeats or premature completion.
- `xdma_terminate_all()` marks the current issued descriptor complete before moving it to terminated state, which is pragmatic for cleanup but may blur the distinction between cancellation and success for upper layers.

## Test/build signals
- Build signal: platform driver named `"xdma"` with `MODULE_DEVICE_TABLE(platform, xdma_id_table)`.
- Probe signal: failures are reported for invalid channel counts, missing IRQ or MMIO resources, regmap init failure, DMA-device registration failure, and IRQ programming problems.
- Functional signal: correct operation requires channel detection through identifier registers, successful per-channel descriptor-pool allocation, ISR-driven descriptor count updates, and proper user IRQ vector table programming when extra IRQs are present.

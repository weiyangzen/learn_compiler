# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00mmio.h

## Purpose
`rt2x00mmio.h` declares the MMIO transport surface for rt2x00 devices. It provides inline CSR accessors, the per-entry MMIO descriptor metadata type, and prototypes for common MMIO initialization, RX completion, queue flush, and busy-register polling helpers.

## Important APIs/Data Structures
- `rt2x00mmio_register_read()` and `rt2x00mmio_register_write()` wrap `readl()` and `writel()` against `rt2x00dev->csr.base + offset`.
- `rt2x00mmio_register_multiread()` and `rt2x00mmio_register_multiwrite()` copy register windows via `memcpy_fromio()` and `__iowrite32_copy()`.
- `struct queue_entry_priv_mmio` stores a little-endian descriptor pointer and its DMA address.
- Declared helpers include `rt2x00mmio_regbusy_read()`, `rt2x00mmio_rxdone()`, `rt2x00mmio_flush_queue()`, `rt2x00mmio_initialize()`, and `rt2x00mmio_uninitialize()`.

## Control Flow
The header itself has no runtime control flow beyond inlines. Callers map the PCI or platform BAR into `rt2x00dev->csr.base`, then use these inlines for direct CSR access. Higher-level MMIO code allocates descriptor memory and stores descriptor pointers in `queue_entry_priv_mmio`; chip drivers later read and write descriptor words through queue entries.

## Dependencies
It depends on `<linux/io.h>` and on core rt2x00 types already visible to includers, especially `struct rt2x00_dev`, `struct data_queue`, `struct queue_entry`, and `struct rt2x00_field32`.

## Integration Points
PCI-facing code maps `csr.base` before any inline access. Chip drivers use this header for CSR operations, descriptor private data, busy-bit polling, and common initialization. The queue layer expects `priv_size` for MMIO queues to match `sizeof(struct queue_entry_priv_mmio)` when descriptor rings are required.

## Risks
The multiwrite helper shifts `length >> 2`, so callers must pass 32-bit-aligned lengths. Inlines do not check `DEVICE_STATE_PRESENT`; callers that need disappearance safety must use higher-level helpers or guard access. Incorrect `csr.base` mapping or stale descriptor DMA addresses can turn all register and ring accesses into memory corruption or device faults.

## Test/Build Signals
Compilation should catch missing type visibility and invalid users of `struct queue_entry_priv_mmio`. Runtime validation comes from successful register reads after PCI BAR mapping, correct descriptor DMA programming, and no alignment-sensitive failures in multiword register writes.

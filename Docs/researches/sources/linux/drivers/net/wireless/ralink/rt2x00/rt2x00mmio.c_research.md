# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00mmio.c

## Purpose
`rt2x00mmio.c` provides common MMIO support for PCI/SoC-style rt2x00 devices. It implements busy-bit register polling, RX completion for descriptor rings, simple queue flushing, coherent descriptor DMA allocation, IRQ registration, and teardown.

## Important APIs/Data Structures
- `rt2x00mmio_regbusy_read()` repeatedly reads an MMIO register until a supplied `struct rt2x00_field32` busy bit clears.
- `rt2x00mmio_rxdone()` processes completed RX ring entries and hands them to `rt2x00lib_rxdone()`.
- `rt2x00mmio_flush_queue()` waits for a queue to become empty.
- `rt2x00mmio_initialize()` allocates coherent descriptor memory for every `struct data_queue` and requests the device IRQ.
- `rt2x00mmio_uninitialize()` frees the IRQ and descriptor DMA memory.
- `struct queue_entry_priv_mmio`, declared in the header, supplies per-entry descriptor virtual and DMA addresses.

## Control Flow
Initialization walks every queue and allocates one coherent descriptor block sized as `queue->limit * queue->desc_size`; each entry receives a pointer into that block. After DMA setup, the common initializer requests the IRQ using the chip driver's `ops->lib->irq_handler`. RX completion repeatedly checks the current RX entry with the chip-specific `get_entry_state()` callback; for each device-completed entry it attaches descriptor metadata to the skb, marks DMA start/done in the rt2x00 library, and invokes RX processing with `GFP_ATOMIC`.

## Dependencies
The file depends on Linux DMA mapping, IRQ APIs, and the rt2x00 queue/library contracts. It uses `rt2x00mmio_register_read()` from `rt2x00mmio.h`, `rt2x00queue_get_entry()`, `get_skb_frame_desc()`, `rt2x00lib_dmastart()`, `rt2x00lib_dmadone()`, and `rt2x00lib_rxdone()`.

## Integration Points
MMIO chip drivers, such as RT61 PCI, plug these helpers into `struct rt2x00lib_ops` as `.initialize`, `.uninitialize`, and `.flush_queue`, and call `rt2x00mmio_rxdone()` from interrupt bottom halves. Chip-specific descriptors live in the coherent memory allocated here but are interpreted by each device driver.

## Risks
Descriptor allocation assumes every queue has valid `limit`, `desc_size`, and `priv_size` values initialized before MMIO setup. Freeing uses the first entry's private descriptor pointer, so partially allocated queues must still be safe to free. RX completion limits each pass to 15 frames and returns whether work remains; interrupt handlers must reschedule when true. Busy-register polling sets `*reg` to `~0` on timeout, so callers must not treat that as a valid register value.

## Test/Build Signals
Build signals include exported symbols resolving for chip modules and successful compilation of DMA/IRQ paths. Runtime signals include successful IRQ allocation, coherent descriptor addresses programmed by chip drivers, RX tasklets draining descriptors, and absence of "Indirect register access failed" or "IRQ allocation failed" errors.

# Research: sources/linux/drivers/infiniband/hw/ionic/ionic_queue.c

## Purpose
`ionic_queue.c` allocates and frees coherent DMA ring buffers used by the Ionic RDMA driver. It normalizes requested depth and stride into power-of-two log2 fields consumed by the inline queue helpers and firmware admin commands.

## Important APIs/Data Structures
The file exports `ionic_queue_init()` and `ionic_queue_destroy()`. The operated structure is `struct ionic_queue`, containing buffer size, DMA address, CPU pointer, producer/consumer indices, mask, depth and stride shifts, and doorbell bits.

## Control Flow
Initialization validates the requested depth and stride, treats depth zero as one, computes `depth_log2` from `depth + 1` so the ring can keep an empty/full hole, computes `stride_log2`, ensures the allocation is at least a page, rejects shifts above sixteen, derives `size` and `mask`, allocates coherent DMA memory, verifies page alignment, and resets indices and doorbell state. Destruction frees the coherent allocation using the stored size, pointer, and DMA address.

## Dependencies
The implementation depends on Linux DMA coherent allocation, `order_base_2()`, page alignment macros, and the structure declared in `ionic_queue.h`. The DMA device is provided by callers, normally `lif_cfg.hwdev`.

## Integration Points
Admin queues, event queues, completion queues, send queues, and receive queues use this allocator before issuing firmware create commands or starting datapath operation. `ionic_queue.h` inline helpers then manipulate the initialized ring fields, and `ionic_fw.h` admin payloads consume `depth_log2`, `stride_log2`, `dma`, and table/page metadata.

## Risks
Depth/stride are rounded up to powers of two, so advertised queue sizes and firmware expectations must account for the hidden hole and alignment expansion. `ionic_queue_destroy()` does not guard against a zero/uninitialized pointer, so callers must only destroy successfully initialized queues or maintain their own state. Stride values that are not powers of two are rounded up in `stride_log2`, affecting actual element spacing.

## Test/Build Signals
Build signals are basic DMA API compatibility. Runtime signals include successful queue allocation for minimum and maximum supported depths, page-aligned buffers, correct full/empty behavior via inline helpers, firmware create commands accepting depth/stride shifts, and clean free on failure paths.

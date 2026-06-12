# Research: sources/linux/drivers/crypto/hisilicon/sec/sec_drv.h

## Purpose
`sec_drv.h` is the shared contract between the legacy HiSilicon SEC hardware driver and its crypto algorithm layer. It defines the SEC block-descriptor layout, queue/ring/request data structures, cipher enumerations, and the exported queue-management function prototypes.

## Important APIs/Data Structures
- `struct sec_bd_info`: the hardware block descriptor format, with bitfield macros for cipher mode, auth mode, key length, DMA address selection, granular lengths, and source/destination addresses.
- `enum sec_cipher_alg`: software-side enumeration mapping supported cipher/mode combinations used by `sec_algs.c`.
- `struct sec_alg_tfm_ctx`: per-transform context holding selected algorithm, DMA-backed key material, a prebuilt request template, and a linked-list backlog.
- `struct sec_request` and `struct sec_request_el`: async request state and per-split subrequest state for oversized or chained operations.
- `struct sec_queue_ring_cmd`, `struct sec_queue_ring_cq`, `struct sec_queue_ring_db`: DMA ring descriptors for command, completion, and debug rings.
- `struct sec_queue`: live queue state, including ring memory, MMIO base, ordering bitmap, optional software queue, and shadow request contexts.
- `struct sec_hw_sgl` / `struct sec_hw_sge`: hardware scatter-gather list format used in descriptors.
- Exported prototypes: `sec_queue_send()`, `sec_queue_can_enqueue()`, `sec_queue_empty()`, `sec_queue_stop_release()`, `sec_queue_alloc_start_safe()`, `sec_alg_callback()`, `sec_algs_register()`, `sec_algs_unregister()`.

## Control Flow
- The header itself is declarative, but it defines the object model for the end-to-end SEC path:
- `sec_drv.c` allocates and manages `sec_dev_info` and `sec_queue` instances, populates ring structures, and invokes `sec_alg_callback()` from IRQ completion.
- `sec_algs.c` fills `sec_bd_info`, wraps it in `sec_request_el`, allocates `sec_hw_sgl` chains, and uses the queue API prototypes declared here.
- Async request completion flows back through the shared `shadow[]` context pointers stored in `struct sec_queue`.

## Dependencies
- Linux crypto headers, kfifo support, scatterlist/DMA types, and generic kernel list/atomic/mutex primitives.
- Requires the C files `sec_drv.c` and `sec_algs.c` to agree on these structure layouts and exported function semantics.

## Integration Points
- Central header included by both halves of the legacy SEC driver, allowing the algorithm layer and hardware layer to share descriptor formats without duplicating definitions.
- The bitfield macros in `struct sec_bd_info` are the main integration boundary with SEC hardware programming.
- Queue API declarations expose just enough of the hardware driver for the crypto layer to allocate queues and submit work asynchronously.

## Risks
- `struct sec_bd_info` is effectively a hardware ABI; any field-size or macro mismatch would corrupt descriptor programming.
- `SEC_MAX_SGE_NUM` is defined twice in the header, which is harmless here because the values match, but it is a maintenance smell.
- Many semantics are encoded as macros embedded in the struct declaration, making accidental misuse or inconsistent masking/shifting easy across callers.

## Test/Build Signals
- The presence of both queue-management and algorithm-registration prototypes confirms this header is the shared seam between `sec_drv.c` and `sec_algs.c`.
- The rich descriptor macro set signals that successful builds are not enough; runtime validation must prove that descriptor packing matches hardware expectations.

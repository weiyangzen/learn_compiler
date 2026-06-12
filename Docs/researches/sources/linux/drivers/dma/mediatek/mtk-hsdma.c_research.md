# Research: sources/linux/drivers/dma/mediatek/mtk-hsdma.c

## Purpose
This file implements the MediaTek High-Speed DMA controller as a ring-based dmaengine memcpy provider. It multiplexes several virtual channels onto one physical channel backed by coherent TX/RX descriptor rings and tracks per-descriptor completion state in software.

## Important APIs/data structures
- `struct mtk_hsdma_device`: controller state containing MMIO base, clock, IRQ, shared physical channel, virtual-channel array, shared lock, and SoC-specific descriptor bit definitions.
- `struct mtk_hsdma_soc`: abstracts SoC-specific `ddone` and `ls0` bits for ring descriptors.
- `struct mtk_hsdma_pchan`: physical-channel state with `struct mtk_hsdma_ring`, allocated ring size, and `atomic_t nr_free`.
- `struct mtk_hsdma_ring`: coherent TX and RX descriptor arrays, callback metadata array, physical addresses, and producer/consumer pointers.
- `struct mtk_hsdma_vchan`: virt-dma channel with completion object, synchronization flag, and `desc_hw_processing` list.
- `struct mtk_hsdma_vdesc`: memcpy descriptor containing source, destination, total length, and residue.
- `struct mtk_hsdma_cb`: software metadata that maps RX ring entries back to virtual descriptors and tags the last PD for completion.

## Control flow
- Probe maps registers, selects SoC-specific bit semantics from DT match data, gets the `hsdma` clock and IRQ, allocates the single physical channel and requested virtual channels, registers the dmaengine and OF controller, initializes hardware, and requests the shared IRQ.
- `mtk_hsdma_hw_init()` enables runtime PM and the clock, clears interrupt enables, and programs the default global control register.
- `mtk_hsdma_alloc_chan_resources()` lazily allocates the physical ring resources when the first virtual channel is opened, using `refcount_t pc_refcnt` to share them across VCs.
- `mtk_hsdma_alloc_pchan()` allocates one coherent block containing TX and RX rings, allocates callback metadata, resets hardware, initializes ring base/count/CPU pointers, enables DMA, configures delayed interrupts, and enables RXDONE interrupts.
- `mtk_hsdma_prep_dma_memcpy()` creates a single virtual descriptor; chunking into hardware-sized physical descriptors happens later when work is issued.
- `mtk_hsdma_issue_vchan_pending()` attempts to map each issued virtual descriptor into free ring slots. Partially mapped descriptors remain on `desc_issued`; fully mapped ones move to `desc_hw_processing`.
- `mtk_hsdma_issue_pending_vdesc()` reserves ring slots atomically, emits TX and RX descriptors, updates source/destination/remaining length, marks the last physical descriptor for VD completion, and advances the hardware TX CPU pointer.
- IRQ handling disables RXDONE, reclaims completed RX descriptors in `mtk_hsdma_free_rooms_in_ring()`, decrements VD residue, completes VDs when their tagged last PD finishes, returns free room to the ring, acknowledges interrupts when the ring is drained, and then opportunistically issues pending work from all VCs.
- `mtk_hsdma_terminate_all()` frees inactive descriptors immediately but must wait for active hardware-owned descriptors to complete because the engine does not offer a safe abort path for in-flight ring entries.
- Remove kills VC tasklets, disables the shared interrupt, synchronizes the IRQ, deinitializes hardware, unregisters the dmaengine device, and unregisters the OF controller.

## Dependencies
- Linux dmaengine core and virt-dma support.
- Device tree match data: `"mediatek,mt7623-hsdma"` and `"mediatek,mt7622-hsdma"`.
- Runtime PM, coherent DMA allocation, and a named `hsdma` clock.
- A single IRQ and MMIO resource.

## Integration points
- Registers as a dmaengine `DMA_MEMCPY` provider with memory-to-memory direction only.
- Supports channel lookup via `of_dma_xlate_by_chan_id`.
- Uses `DMA_RESIDUE_GRANULARITY_SEGMENT` and exposes copy alignment of 4 bytes.
- Shares one physical engine among multiple virtual channels, making the software scheduler the main integration point for concurrency.

## Risks
- There is no forceful termination path for descriptors already mapped into the ring; `terminate_all` can block waiting for hardware to finish.
- Ring-space accounting depends on `atomic_t nr_free` and careful host/IRQ cooperation. Bugs here would corrupt the ring quickly.
- Callback metadata (`struct mtk_hsdma_cb`) is essential because hardware completion does not identify the owning virtual descriptor; stale or null pointers are treated as serious errors.
- Probe currently calls `mtk_hsdma_hw_init(hsdma);` before checking its return value, so init failures from clock/PM setup may be underreported or mishandled.
- Residue reporting reflects software-tracked state and may lag until RX descriptor reclamation runs.

## Test/build signals
- Built when `CONFIG_MTK_HSDMA` is enabled.
- `COMPILE_TEST` in Kconfig broadens build coverage.
- Positive runtime signals include successful ring allocation, no `cb->vd cannot be null` errors, and no busy-wait timeout from `mtk_hsdma_busy_wait()`.
- Good test scenarios include:
  - large memcpy operations that span many physical descriptors
  - multiple VCs contending for the single PC
  - teardown while descriptors are active
  - residue checks during partial completion

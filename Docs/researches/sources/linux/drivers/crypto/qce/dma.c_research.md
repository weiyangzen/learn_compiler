# Research: sources/linux/drivers/crypto/qce/dma.c

## Purpose
Provides QCE-specific DMA resource allocation and thin wrappers for building and issuing paired RX/TX DMAengine transfers plus SG-table extension helpers.

## Important APIs/Data Structures
- `devm_qce_dma_request()`: acquires `tx` and `rx` DMA channels, allocates the combined result/ignore buffer, and registers a devm cleanup action.
- `qce_dma_prep_sgs()`: arms RX and TX SG transfers with the requested callback.
- `qce_dma_issue_pending()`: starts both channels.
- `qce_dma_terminate_all()`: tears both channels down.
- `qce_sgtable_add()`: copies SG entries into a destination `sg_table`, trimming to `max_len`.
- Internal helpers:
  - `qce_dma_release()`
  - `qce_dma_prep_sg()`

## Control Flow
- Core probe calls `devm_qce_dma_request()` once per device.
- Algorithm handlers construct source/destination SGs, then call `qce_dma_prep_sgs()` to queue a memory-to-device transfer on RX and a device-to-memory transfer on TX.
- After `qce_dma_issue_pending()`, the hardware register programming path starts the engine.
- Completion handlers terminate channels and unmap SGs.

## Dependencies
- Uses DMAengine and scatterwalk/SG APIs.
- The result buffer size/layout comes from `dma.h`.

## Integration Points
- Used directly by `sha.c`, `skcipher.c`, and `aead.c`.
- `qce_sgtable_add()` is the common SG-construction primitive for appending payload and result-dump buffers.

## Risks
- DMA direction naming is from the engine’s pipe perspective rather than semantic crypto direction; misuse by callers would silently invert transfers.
- `qce_sgtable_add()` trusts the destination table to have enough preallocated entries.
- The result/ignore buffer is allocated with plain `kmalloc`, so callers depend on DMA mapping rather than coherent allocation.

## Test/Build Signals
- Probe success confirms both named DMA channels exist.
- Runtime signal is that result dumps arrive and IV/tag extraction works, which requires SG augmentation and paired DMA setup to be correct.

# Research: sources/linux/drivers/comedi/drivers/mite.h

## Purpose
This header publishes the shared types, function prototypes, and a small set of register macros for the MITE DMA helper layer used by Comedi PCI drivers.

## Important APIs/data structures
- `struct mite_dma_desc` describes one hardware DMA link descriptor.
- `struct mite_ring` owns descriptor memory and the DMA-visible descriptor base address.
- `struct mite_channel` records channel index, direction, completion state, and assigned ring.
- `struct mite` owns the PCI device pointer, MMIO mapping, channel array, detected channel count, FIFO size, and a spinlock.
- Public APIs include attachment/detachment, ring allocation, channel request/release, DMA prepare/arm/disarm, and buffer sync helpers.

## Control flow
The header itself contains no executable flow, but it defines the lifecycle expected by clients:
1. Attach a `struct mite` to a Comedi device.
2. Allocate a ring and bind it to a DMA channel.
3. Initialize descriptors and prepare the channel.
4. Arm/disarm DMA and synchronize progress with Comedi async buffers.
5. Release the channel, free the ring, and detach the MITE object.

## Dependencies
- Linux spinlock support.
- Implementation in `mite.c`.
- Client drivers that include the header and call the exported helper functions.

## Integration points
- Forms the public interface between `mite.c` and other Comedi drivers.
- Exposes the window-control register macros (`MITE_IODWBSR`, `MITE_IODWBSR_1`, `MITE_IODWCR_1`, `WENAB`) that some client drivers may need outside the helper implementation.
- Uses forward declarations to avoid pulling large header graphs into every consumer.

## Risks
- The header exposes concrete internal structures rather than opaque handles, so ABI changes can ripple into all consumers.
- Ownership rules for rings and channels are implicit in the API shape rather than documented in comments here.
- Only a subset of MITE registers is published; consumers still need implementation knowledge or additional local defines for advanced use.

## Test/build signals
- This header has no standalone build logic or tests.
- Its correctness is exercised indirectly by any driver that includes it and links against `mite.c`.
- The narrow public surface and forward declarations are good signs for compile-time integration, but not for behavioral assurance.

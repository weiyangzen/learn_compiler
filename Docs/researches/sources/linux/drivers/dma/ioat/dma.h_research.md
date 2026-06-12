# Research: sources/linux/drivers/dma/ioat/dma.h

## Purpose
`dma.h` is the internal contract for the IOAT driver family. It defines device/channel/ring data structures, state bits, ring math helpers, and the internal function prototypes shared across `dma.c`, `init.c`, `prep.c`, and `sysfs.c`.

## Important APIs/Data Structures
- `struct ioatdma_device` models one PCI IOAT engine, including MMIO base, DMAengine device, MSI-X vectors, DCA provider, capability bits, and channel table.
- `struct ioatdma_chan` models one hardware channel and its software ring state, timer/tasklet infrastructure, completion writeback, locks, and interrupt coalescing fields.
- `struct ioat_ring_ent` is the software wrapper for all descriptor flavors, carrying a union of hardware descriptor views plus `dma_async_tx_descriptor` state.
- `struct ioat_sed_ent` tracks super-extended descriptors for RAID16/PQ operations.
- Ring helpers such as `ioat_ring_size()`, `ioat_ring_active()`, `ioat_ring_pending()`, `ioat_ring_space()`, and `ioat_get_ring_ent()` encode circular-buffer semantics.
- MMIO helpers such as `ioat_chansts()`, `ioat_chanerr()`, `ioat_suspend()`, `ioat_reset()`, and `ioat_set_chainaddr()` abstract repeated register access patterns.

## Control Flow
- This header does not execute logic itself, but it shapes control flow in the implementation files by defining the ring indexing model (`head`, `issued`, `tail`) and channel state flags (`IOAT_CHAN_DOWN`, `IOAT_RUN`, `IOAT_CHAN_ACTIVE`, etc.).
- Prep paths allocate and populate `ioat_ring_ent` objects against the ring layout described here.
- Runtime cleanup and reset paths use the inline helpers to read status, classify channel state, and update hardware chain pointers.

## Dependencies
- Includes Linux DMAengine, DMA pool, cache, PCI ID, circular buffer, and interrupt headers.
- Pulls in IOAT-specific register/descriptor definitions from `registers.h` and `hw.h`.

## Integration Points
- Shared by all IOAT implementation files in this subset.
- Exposes the internal entry points that `init.c` wires into the DMAengine core and that `sysfs.c` uses for kobject/sysfs integration.
- The layout of `struct ioat_ring_ent` and `struct ioatdma_chan` is the glue between descriptor preparation (`prep.c`) and completion processing (`dma.c`).

## Risks
- The ring-accounting helpers assume power-of-two sizing and a permanently reserved descriptor slot; changes that ignore those assumptions can break in-flight accounting.
- Channel state is maintained with bitfields and multiple locks (`prep_lock`, `cleanup_lock`); misuse in future code can introduce races that are hard to diagnose.
- The channel `descs` array is sized for the maximum ring order, so any change to descriptor sizing constants must stay synchronized with chunk math.

## Test/Build Signals
- This header is purely structural; build success mainly means all IOAT compilation units still agree on types and helper signatures.
- Runtime signals come from the self-test and normal DMAengine operations that depend on the ring helpers and state layout defined here.
